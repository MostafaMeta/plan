# Implementation Plan — Admin Console API Gaps

**Feature Folder:** `AGENT/features/admin-console-gaps/`
**Status:** Stage 1 — Awaiting Explicit Approval (Updated with PD-2 Option B & PD-3 FK Review)
**Base Branch Target (for Stage 2):** `origin/main` (currently `5dfd13c`, to be re-fetched upon Stage 1 approval)
**Affected Modules:** `src/modules/platform/admin`, `src/modules/identity/audit`, `src/modules/identity/tenants`, `src/modules/catalog/plans`, `src/modules/catalog/entitlement-keys`

---

## 1. Scope, Requirements, and Acceptance Criteria

### 1.1 Background & Problem Statement
Connecting the admin console on 20 Dec revealed four API gaps on `main`:
1. **`GET /admin/v1/billing/subscriptions`** omits customer metadata (`tenant`) and `billingInterval`, forcing the UI to display a raw tenant UUID and guess monthly vs yearly from the period length (Design 11.10 shows customer name and billing interval).
2. **`GET /admin/v1/audit` and `GET /admin/v1/customers/:tenantId/audit`** return only raw actor IDs (`actorStaffId`, `actorUserId`, `actorApiKeyId`), so the activity log cannot display who performed each action (Designs 11.3 and 11.11 / BRD §16 require every action to be shown under the actor's name).
3. **`GET /admin/v1/customers` and `GET /admin/v1/customers/:tenantId`** populate `plans` / `subscriptions` strictly from returned `subscriptions` rows, so a personal account with no active/live personal subscription (free account, or one whose paid subscription was cancelled) does not show `personal_free` — whereas `GET /api/v1/me` already resolves a personal tenant with no live personal subscription to `personal_free`.
4. **`GET /admin/v1/catalog/entitlement-keys`** requires `prices.manage` (`super_admin` only), so `support` and `sales` (who hold `customers.read` and can open customer profiles) receive `403 FORBIDDEN` and fall back to raw entitlement keys instead of Arabic labels and units.

### 1.2 Requirements
1. **`GET /admin/v1/billing/subscriptions`:** Each item adds `tenant: { id, name, kind }` (where `kind` is strictly `TenantKind = "business" | "personal"`, read with one batch query per page) and `billingInterval` (from the subscription row), while keeping existing fields (including `tenantId`) intact.
2. **`GET /admin/v1/audit` and `GET /admin/v1/customers/:tenantId/audit`:** Each row adds `actorName: string | null` (the staff member's or user's `fullName`; `null` for `api_key`, `system`, and `deleted_user`), read with batched per-page lookup(s) (no per-row queries). Deleted users keep `actorSnapshot` unchanged.
3. **`GET /admin/v1/customers` and `GET /admin/v1/customers/:tenantId` (including Confirmed PD-2 Option B):**
   - A `personal` tenant with **no live personal subscription** (`status` in `active | past_due | restricted | suspended`) shows the `personal_free` catalog plan (`شخصي مجاني`):
     - In **`GET /admin/v1/customers`** (`plans[]`): shows `{ product: "personal", code: "personal_free", name: "شخصي مجاني" }` as the current personal plan whenever there is no live personal subscription (including when only a historical `cancelled` paid personal subscription exists).
     - In **`GET /admin/v1/customers/:tenantId`** (`subscriptions[]`): includes the synthetic `{ product: "personal", plan: { id, code: "personal_free", name: "شخصي مجاني" }, status: "active" }` entry as the current free plan. If the personal tenant also has a historical `cancelled` paid Plus/Pro subscription returned by `findEligibleByTenantIds`, that historical row is **retained unchanged** with its actual `status: "cancelled"` for historical visibility — meaning the Profile `subscriptions[]` array may contain **two** `product: "personal"` entries (the synthetic `active` `personal_free` current plan and the historical `cancelled` paid subscription).
   - Never modify, delete, reactivate, or mutate any historical `cancelled` subscription row.
4. **`GET /admin/v1/catalog/entitlement-keys`:** Readable with `customers.read` (`super_admin`, `support`, `sales`). `POST /admin/v1/catalog/entitlement-keys` and `PUT /admin/v1/catalog/entitlements` remain gated by `prices.manage` (`super_admin` only).

### 1.3 Acceptance Criteria
1. Every item returned by `GET /admin/v1/billing/subscriptions` includes `tenant: { id, name, kind }` (`kind: "business" | "personal"`) and `billingInterval`, with zero per-row tenant queries (at most 1 batched tenant query per page). Missing tenant references are treated as a Data Integrity Anomaly (logged + `500 INTERNAL_ERROR`), never fabricated with invalid values like `kind: ""`.
2. Both `GET /admin/v1/audit` and `GET /admin/v1/customers/:tenantId/audit` populate `actorName` with the staff member's `fullName` for staff actions, the user's `fullName` for customer user actions, and `null` for `api_key`, `system`, and `deleted_user` rows (`actorSnapshot` preserved unchanged), with batched lookups per page.
3. A free personal account shows `personal_free` (`شخصي مجاني`) in `GET /admin/v1/customers` (`plans`) and `GET /admin/v1/customers/:tenantId` (`subscriptions`, `product: "personal"`, `status: "active"`); a Plus or Pro personal account with a live subscription still shows its paid plan; a personal account with only a historical `cancelled` Plus/Pro subscription shows `personal_free` in `GET /admin/v1/customers` (`plans`) AND shows **both** the synthetic `active` `personal_free` entry and the retained historical `cancelled` Plus/Pro entry in `GET /admin/v1/customers/:tenantId` (`subscriptions`).
4. `support` and `sales` receive `200` on `GET /admin/v1/catalog/entitlement-keys` and still receive `403` on `POST /admin/v1/catalog/entitlement-keys` and `PUT /admin/v1/catalog/entitlements` (`super_admin` gets `200`/`201`/`204`; `finance` and `deliverability` get `403` on all three).
5. Unit (and route-level) tests cover all four fixes, PD-2 Option B, and PD-3 anomaly handling; the Postman collection examples in `docs/postman/Mail-Real all team.postman.json` are updated and validated as valid JSON.

### 1.4 Out of Scope
- Any database schema or Prisma migration changes (all needed columns and FK constraints already exist).
- Changes to the customer-facing `GET /api/v1/audit` response contract (R21 privacy rules remain untouched).
- Changes to `STAFF_PERMISSIONS_MATRIX` in `src/core/auth/permissions.ts` (`super_admin`, `support`, and `sales` already hold `customers.read`).
- Any mutations to historical `cancelled` subscriptions.
- Any frontend changes.

---

## 2. Review Findings and Relevant BRD / Schema Lesson References

### 2.1 BRD & Design References
- **BRD §5.2 (Meta Software Staff Roles):** Defines the 5 staff roles (`super_admin`, `support`, `finance`, `deliverability`, `sales`). `support` and `sales` can view customer accounts (`customers.read`); only `super_admin` can manage pricing/catalog (`prices.manage`).
- **BRD §16 (Super Admin Console):** States "وكل فعل فيها يُسجَّل باسم من نفّذه" ("every action in it is logged under the name of who performed it"), and describes Customers (profile + current plan), Subscriptions (all subscriptions & status), and Activity Log.
- **BRD §14.1 / D-17 (`personal_free`):** Personal accounts start on the free tier (`personal_free`, `شخصي مجاني`) with no paid subscription row until upgraded to `personal_plus` or `personal_pro`.
- **Designs referenced by task:** `11.2`, `11.3`, `11.10`, `11.11`.

### 2.2 Schema Lessons, Prisma Schema & Referential Integrity Review (PD-3 Evidence)
- **`prisma/schema/billing.prisma` (`Subscription`, lines 1–9, 105–128):**
  - `SubscriptionStatus` enum: `trialing | active | past_due | restricted | suspended | cancelled | ended`.
  - `Subscription.tenantId` is **non-nullable** `String @map("tenant_id") @db.Char(36)`.
  - `Subscription.billingInterval` is `BillingInterval @default(yearly) @map("billing_interval")` (`monthly | yearly`). `SubscriptionRepository.listForAdmin` (`subscription.repository.ts:222`) already selects `billingInterval: true`.
  - `billing.prisma` intentionally omits a Prisma `@relation` field to `Tenant` to keep multi-file module schemas decoupled, **but the database enforces a strict Foreign Key constraint**.
- **`prisma/schema/identity.prisma` (`Tenant`, `TenantKind`, `User`, `StaffUser`, `AuditLog`):**
  - `TenantKind` enum (`identity.prisma:1-4`): strictly `business | personal` (non-nullable on `Tenant.kind`, line 94). `Tenant.name` is non-nullable `VarChar(120)` (line 95).
  - `users.full_name`, `staff_users.full_name` are non-nullable.
  - `audit_log` (Schema Lesson §7 / lines 875–940) has `actor_user_id`, `actor_staff_id`, `actor_api_key_id`, `actor_type`, `actor_snapshot` and CHECK constraint `audit_log_at_most_one_actor_chk`. Append-only (`2` year retention).
- **Database Foreign Key Constraint for `subscriptions.tenant_id` (PD-3 Investigation):**
  - **`prisma/migrations/20261021160000_billing_init/migration.sql:189`:**
    ```sql
    ALTER TABLE `subscriptions`
      ADD CONSTRAINT `subscriptions_tenant_id_fkey`
      FOREIGN KEY (`tenant_id`) REFERENCES `tenants`(`id`)
      ON DELETE RESTRICT ON UPDATE RESTRICT;
    ```
  - **`subscriptions.live_key` generated column (`20261021160000_billing_init/migration.sql:18-22`):**
    `IF(status IN ('trialing', 'active', 'past_due', 'restricted', 'suspended'), CONCAT(tenant_id, ':', product), NULL) STORED` with `UNIQUE INDEX subscriptions_live_key_uq(live_key)` — confirming the DB-level definition of a live subscription excludes `cancelled` and `ended`.
  - **Later migration check:** Inspected every migration touching `subscriptions` (`20261109120000_billing_checkout`, `20261220120000_encrypt_kashier_card_token`, `20261231120000_workspace_gaps_and_content_s3_key`). None drops or modifies `subscriptions_tenant_id_fkey`.
  - **Tenant Deletion & Purge Lifecycle Verification:**
    - Account deletion (`changeStatus(..., to: "deleted")`) is a soft status transition (`tenants.status = 'deleted'`); the `tenants` row remains present for the 5-year retention period (`retention.deleted_account_years`).
    - The only workflow that physically deletes a `tenants` row is `runFinalDeletedAccountPurge` (`src/apps/wire-retention-deps.ts:316-455`), which executes inside a **single atomic `db.$transaction`**:
      - Step 2 (`wire-retention-deps.ts:406` → `purgeTenantInvoicesAndSubscriptionsForFinalPurgeInTx` in `src/modules/billing/final-purge.repository.ts:68-95`): executes `DELETE FROM subscriptions WHERE tenant_id = ?` (after deleting `subscription_plan_history`, `invoices`, and `subscription_addons`).
      - Step 6 (`wire-retention-deps.ts:443` → `purgeTenantIdentityRowsInTx` in `src/modules/identity/tenants/tenant-final-purge.repository.ts:214`): executes `DELETE FROM tenants WHERE id = ?` last in the same transaction.
  - **PD-3 Conclusion:** A `subscriptions` row without a matching `tenants` row is **impossible in any valid committed database state** (`NOT NULL` + `FOREIGN KEY ... ON DELETE RESTRICT ON UPDATE RESTRICT` + atomic single-transaction purge deleting `subscriptions` before `tenants`). A missing tenant during hydration can only indicate a **Data Integrity Anomaly** (corrupted data / bypassed FK checks) or an extreme non-transactional mid-read purge race on a 5-year-old deleted tenant. Either way, silently fabricating `{ name: "", kind: "" }` is **forbidden** because it violates the `TenantKind` domain (`business | personal`) and masks corruption.
- **`prisma/schema/catalog.prisma` (`Plan`, `EntitlementKey`):**
  - `plans` has `@unique` `code` (`plans_code_uq`), `id`, `product`, `nameAr`, `nameEn`, `isActive`. Seeded in `prisma/seed/catalog.seed.ts:264` with `code: "personal_free"`, `product: "personal"`, `nameAr: "شخصي مجاني"`, `nameEn: "Personal Free"`.

### 2.3 Source Code & Repository Findings
1. **Git state:** Current local branch is `feat/frontend-api-bugs-pq-readiness` at `ac4feaa` (clean working tree; 11 existing stashes preserved untouched). `origin/main` is at `5dfd13c` (to be freshly fetched via `git fetch origin main` before branching in Stage 2).
2. **Subscriptions list (`overview.repository.ts:189-250`, `overview.service.ts:52-63`):**
   - `subscriptionRepository.listForAdmin` already returns `billingInterval`.
   - `overview.repository.ts` already imports `tenantRepository` from `../../identity/index.js`; adding `TenantRepository.findCoreByIds(tenantIds)` returning `Array<{ id: string; name: string; kind: TenantKind }>` adds zero new module dependency edges and keeps `TenantKind` strictly typed.
   - Error-handling convention verified in `src/modules/identity/tenants/tenant.repository.ts:26-50`: stored data integrity anomalies log via `logger.error({ ...ids }, "...")` and throw `new AppError("INTERNAL_ERROR", 500)`.
3. **Audit lists (`audit.repository.ts`, `admin.repository.ts:145-156`, `admin.service.ts:129-163`):**
   - `AuditRepository` already has `findStaffNamesByIds(staffIds)` (lines 672–683) used by customer-facing `AuditService.list()`.
   - `auditRepository.list()` is shared by 3 callers: (a) customer-facing `AuditService.list()`, (b) `AdminCustomerRepository.findLastBlockedFromStatus()`, and (c) `AdminCustomerRepository.listTenantAudit()`.
   - Enriching `actorName` via `AdminAuditLogItem` (`AuditLogItem & { actorName: string | null }`) in the admin audit read paths leaves customer-facing `GET /api/v1/audit`, `auditRepository.record()`, and `findLastBlockedFromStatus()` unaffected.
   - `anonymizeTenantAuditLogsInTx` (`tenant-final-purge.repository.ts:116-152`) sets `actor_type = 'deleted_user'`, `actor_snapshot = { deletedAt, anonymised: true }`, clears `actor_user_id = NULL`, and leaves `actor_staff_id` untouched. Resolving `actorName` from `actorStaffId` else `actorUserId` else `null` returns `null` for deleted/purged customer users and deleted viewers while preserving staff names and `actorSnapshot`.
4. **Personal Free fallback & `findEligibleByTenantIds` review (`admin.repository.ts:165-295`, `subscription.repository.ts:130-154`, `me.repository.ts` on `origin/main`, `plan.repository.ts`):**
   - **Critical finding on `findEligibleByTenantIds`:** `subscription.repository.ts:135` queries `status: { notIn: ["ended", "trialing"] }`, which returns `active`, `past_due`, `restricted`, `suspended`, **and `cancelled`**!
   - Therefore, checking merely `!eligibleSubs.some((s) => s.product === "personal")` would **incorrectly** treat a `cancelled` personal subscription as an active personal subscription.
   - To distinguish a **live/active personal subscription** from a returned historical `cancelled` row, define:
     ```ts
     const LIVE_PERSONAL_SUBSCRIPTION_STATUSES = new Set([
       "active",
       "past_due",
       "restricted",
       "suspended",
     ]);
     ```
     (Aligned with `subscriptions.live_key` and `me.repository.ts`'s `LIVE_SUBSCRIPTION_STATUSES`, noting `trialing` is already excluded by `findEligibleByTenantIds` and personal accounts have no trial.)
   - Check `hasLivePersonalSub = rawTenantSubs.some((s) => s.product === "personal" && LIVE_PERSONAL_SUBSCRIPTION_STATUSES.has(s.status))` (inspected on the tenant's returned rows, never treating a `cancelled` row as live).
   - `PlanRepository.findActiveByCode(code)` returns `QuotePlan` without `nameAr`/`nameEn`. Adding `PlanRepository.findDisplayByCode(code)` returning `{ id, code, nameAr, nameEn } | null` avoids altering `QuotePlan` or existing callers.
5. **Entitlement-key route guard (`entitlement-key.routes.ts:12-19`, `permissions.ts:213-260`):**
   - Changing only `GET /entitlement-keys` from `requireStaffCan("prices.manage")` to `requireStaffCan("customers.read")` grants `200` to `super_admin`, `support`, and `sales`, while keeping `403` for `finance` and `deliverability`. `POST /entitlement-keys` and `PUT /entitlements` remain `requireStaffCan("prices.manage")` (`super_admin` only).
6. **Postman collection (`docs/postman/Mail-Real all team.postman.json`):**
   - All 6 endpoints already exist in the collection with `response: []` (0 saved examples).

---

## 3. Confirmed Requirements, Proposed Decisions, and Unresolved Questions

### 3.1 Confirmed Requirements & Decisions
- **CR-1:** `GET /admin/v1/billing/subscriptions` items include `tenant: { id, name, kind }` (batched per page, `kind: TenantKind`) and `billingInterval` (from subscription row), preserving `tenantId` and all existing fields.
- **CR-2:** `GET /admin/v1/audit` and `GET /admin/v1/customers/:tenantId/audit` items include `actorName: string | null` (staff or user `fullName`, `null` for `api_key`, `system`, and `deleted_user`; `actorSnapshot` unchanged).
- **CR-3 + PD-2 Option B (Confirmed by User):**
  - Distinguish a **live personal subscription** (`status` in `active | past_due | restricted | suspended`) from a historical `cancelled` subscription returned by `findEligibleByTenantIds`.
  - **`GET /admin/v1/customers/:tenantId` (Profile `subscriptions[]`):**
    - Historical `cancelled` personal Plus/Pro subscriptions remain visible with their actual `status: "cancelled"` (never modified, deleted, or reactivated).
    - Whenever a `personal` tenant has **no live personal subscription**, also include the synthetic current free-plan entry `{ product: "personal", plan: { id: personalFreePlan.id, code: "personal_free", name: personalFreePlan.nameAr }, status: "active" }`.
    - When both exist, the Profile `subscriptions[]` array contains **two** `product: "personal"` entries: the synthetic `active` `personal_free` entry (placed first as the current plan) followed by the historical `cancelled` paid subscription (retained for historical visibility).
  - **`GET /admin/v1/customers` (List `plans[]`):**
    - Because `plans[]` carries `{ product, code, name }` without a `status` field and represents the customer's current plan(s), for a `personal` tenant with **no live personal subscription** (whether 0 personal rows exist or only a historical `cancelled` personal row exists), `plans[]` shows `{ product: "personal", code: "personal_free", name: "شخصي مجاني" }` as the `personal` entry (replacing any `cancelled` personal row in the status-less `plans[]` summary while leaving non-personal products unchanged and never touching DB rows).
    - When a `personal` tenant has a live paid personal subscription (`active | past_due | restricted | suspended`), `plans[]` shows that paid plan (`personal_plus` / `personal_pro`), and `personal_free` is NOT added.
- **CR-4:** `GET /admin/v1/catalog/entitlement-keys` uses `requireStaffCan("customers.read")`; `POST /entitlement-keys` and `PUT /entitlements` stay `requireStaffCan("prices.manage")`.
- **CR-5:** Unit/route tests for each fix + updated Postman examples in `docs/postman/Mail-Real all team.postman.json`.

### 3.2 Proposed Implementation Decisions (For Explicit Stage 1 Confirmation)
- **PD-1 (Audit batch lookup — two tables in parallel):** Because staff live in `staff_users` and customer users live in `users`, enriching one audit page executes at most one batched `IN (...)` query on `staff_users` (when `actorStaffId`s exist on the page) and at most one batched `IN (...)` query on `users` (when `actorUserId`s exist on the page), in parallel via `Promise.all` (0 queries for any absent kind; never per-row). Enriching in the admin audit read path (`AdminAuditLogItem`) leaves customer-facing `GET /api/v1/audit`, `auditRepository.record()`, and `findLastBlockedFromStatus()` completely unaffected.
- **PD-3 (Missing Tenant on `GET /admin/v1/billing/subscriptions` — Data Integrity Anomaly Handling):**
  - Based on the verified FK constraint (`subscriptions_tenant_id_fkey ON DELETE RESTRICT ON UPDATE RESTRICT`) and atomic single-transaction final purge (`wire-retention-deps.ts` + `billing/final-purge.repository.ts`), a subscription without a tenant is **impossible in valid committed data**.
  - **Proposed handling:** Keep `AdminSubscriptionListItem.tenant` strictly typed as `{ id: string; name: string; kind: TenantKind }` (never `kind: ""` and never nullable). If `tenantById.get(s.tenantId)` is missing during `OverviewRepository.listSubscriptions`, treat it as a **Data Integrity Anomaly**: log via `logger.error({ subscriptionId: s.id, tenantId: s.tenantId }, "Subscription references missing tenant")` and throw `new AppError("INTERNAL_ERROR", 500)` — matching the exact data-integrity error convention in `src/modules/identity/tenants/tenant.repository.ts:26-50` and returning a safe `500 INTERNAL_ERROR` envelope through the central error handler without leaking internal details.
- **PD-4 (Plan display name language & missing `personal_free` catalog row):**
  - Both `listCustomers` (`plans[].name`) and `getCustomerProfile` (`subscriptions[].plan.name`) use `plan.nameAr` (`admin.repository.ts:222, 286`), so `personal_free` uses `personalFreePlan.nameAr` (`"شخصي مجاني"`).
  - If `planRepository.findDisplayByCode("personal_free")` unexpectedly returns `null` (e.g., unseeded test DB), log `logger.warn({ code: "personal_free" }, "Catalog plan personal_free not found")` and skip synthesizing an invalid empty-id plan object rather than throwing or fabricating `id: ""`.

### 3.3 Unresolved Questions
No unresolved business ambiguities remain. Please confirm **PD-3** (treating a missing tenant reference on `subscriptions` as a logged `500 INTERNAL_ERROR` Data Integrity Anomaly rather than fabricating a fallback) and provide your explicit Stage 1 approval along with the exact feature branch name.

---

## 4. Existing Functionality and Components to Reuse

- **`SubscriptionRepository.listForAdmin`** (`src/modules/billing/subscriptions/subscription.repository.ts`): Already selects and returns `billingInterval` — zero changes needed in `billing`.
- **`AuditRepository.findStaffNamesByIds`** (`src/modules/identity/audit/audit.repository.ts`): Already performs batched `staffUser.findMany` for `{ id, fullName }` — reuse and mirror with `findUserNamesByIds`.
- **`TenantRepository`** (`src/modules/identity/tenants/tenant.repository.ts`): Already imported in `overview.repository.ts` via `src/modules/identity/index.ts`; extend additively with `findCoreByIds` returning `TenantKind`.
- **`PlanRepository`** (`src/modules/catalog/plans/plan.repository.ts`): Already imported in `admin.repository.ts` via `src/modules/catalog/index.ts`; extend additively with `findDisplayByCode`.
- **`logger`** (`src/core/logger/logger.ts`) and **`AppError`** (`src/core/errors/app-error.ts`): Reused for PD-3 Data Integrity Anomaly logging and `500 INTERNAL_ERROR`.
- **`requireStaff` / `requireStaffCan`** (`src/core/auth/staff-auth.ts`) and **`STAFF_PERMISSIONS_MATRIX`** (`src/core/auth/permissions.ts`): Reused directly as-is for `customers.read` and `prices.manage`.
- **Existing test helpers & patterns:** `jest.spyOn` repository unit test style (`overview.repository.test.ts`, `admin.repository.test.ts`, `audit.service.test.ts`) and Supertest + `createApp` + `signStaffAccessToken` route test pattern (`infrastructure.routes.test.ts`).

---

## 5. Files / Modules to Create or Modify and Their Responsibilities

### Modified Source Files
1. **`src/modules/identity/tenants/tenant.repository.ts`**
   - Import `TenantKind` from `@prisma/client`.
   - Add `findCoreByIds(tenantIds: string[]): Promise<Array<{ id: string; name: string; kind: TenantKind }>>` (deduplicates IDs, returns `[]` immediately on empty input, single `db.tenant.findMany` query).
2. **`src/modules/platform/admin/overview.service.ts`**
   - Import `type { TenantKind } from "@prisma/client"`.
   - Update `AdminSubscriptionListItem` interface to add `tenant: { id: string; name: string; kind: TenantKind }` and `billingInterval: string` (preserving `tenantId: string` and all existing fields).
3. **`src/modules/platform/admin/overview.repository.ts`**
   - Import `type { TenantKind } from "@prisma/client"`, `AppError`, and `logger`.
   - Update `listSubscriptions` return type and implementation to fetch `tenantRepository.findCoreByIds(tenantIds)` in `Promise.all` alongside `planRepository.findManyByIds(planIds)` (single batched query per page, zero per-row queries).
   - For each subscription row: look up `tenantById.get(s.tenantId)`. If missing, log `logger.error({ subscriptionId: s.id, tenantId: s.tenantId }, "Subscription references missing tenant")` and throw `new AppError("INTERNAL_ERROR", 500)` (PD-3). Otherwise attach `tenant: { id: tenant.id, name: tenant.name, kind: tenant.kind }` and `billingInterval: s.billingInterval`.
4. **`src/modules/identity/audit/audit.repository.ts`**
   - Add `AdminAuditLogItem` (`AuditLogItem & { actorName: string | null }`) and `ListAdminAuditLogsResult` (`{ items: AdminAuditLogItem[]; nextCursor: string | null }`).
   - Add `findUserNamesByIds(userIds: string[]): Promise<Map<string, string>>` to `AuditRepository` interface and `PrismaAuditRepository` (deduplicated, short-circuits on empty array). Deduplicate `staffIds` in `findStaffNamesByIds`.
   - Export pure helper `toAdminAuditLogItem(r: AuditLogItem, staffNamesById: ReadonlyMap<string, string>, userNamesById: ReadonlyMap<string, string>): AdminAuditLogItem`.
5. **`src/modules/catalog/plans/plan.repository.ts`**
   - Add `findDisplayByCode(code: string, client?): Promise<{ id: string; code: string; nameAr: string; nameEn: string } | null>` using `client.plan.findUnique({ where: { code }, select: { id: true, code: true, nameAr: true, nameEn: true } })`.
6. **`src/modules/platform/admin/admin.repository.ts`**
   - Define `LIVE_PERSONAL_SUBSCRIPTION_STATUSES = new Set(["active", "past_due", "restricted", "suspended"])` and helper `hasLivePersonalSubscription(rows)` — never equating a returned `cancelled` row with an active/live personal subscription.
   - Add private helper `attachActorNames(page: ListAuditLogsResult): Promise<ListAdminAuditLogsResult>` calling `auditRepository.findStaffNamesByIds` and `auditRepository.findUserNamesByIds` in `Promise.all` and mapping via `toAdminAuditLogItem`.
   - Update `listPlatformAudit` and `listTenantAudit` to return `Promise<ListAdminAuditLogsResult>` via `attachActorNames`.
   - Update `listCustomers`:
     - Detect whether any tenant on the page has `tenant.kind === "personal"` and `!hasLivePersonalSubscription(subsByTenant.get(tenant.id) ?? [])`.
     - Fetch `planRepository.findDisplayByCode("personal_free")` at most once per page (in `Promise.all` alongside `planRepository.findManyByIds(planIds)` when needed; 0 queries otherwise).
     - For each personal tenant without a live personal subscription: omit any non-live (`cancelled`) personal row from the status-less `plans[]` summary and include `{ product: "personal", code: personalFreePlan.code, name: personalFreePlan.nameAr }` (when `personalFreePlan` is found; warn if absent). Non-personal products and paid live personal subscriptions remain unchanged.
   - Update `getCustomerProfile`:
     - Keep all mapped rows from `dedupeByProduct(subscriptionRows)` (preserving any historical `cancelled` paid personal subscription with its actual `status: "cancelled"`).
     - When `tenantInfo.kind === "personal"` and `!hasLivePersonalSubscription(subscriptionRows)`: fetch `planRepository.findDisplayByCode("personal_free")` in `Promise.all` with `planRepository.findManyByIds(planIds)`, and prepend `{ product: "personal", plan: { id: personalFreePlan.id, code: personalFreePlan.code, name: personalFreePlan.nameAr }, status: "active" }` to `subscriptions[]` so the current free plan appears alongside (and ahead of) any historical `cancelled` paid subscription.
7. **`src/modules/platform/admin/admin.service.ts`**
   - Update return type annotations of `listPlatformAudit` and `listTenantAudit` from `ListAuditLogsResult` to `ListAdminAuditLogsResult`.
8. **`src/modules/catalog/entitlement-keys/entitlement-key.routes.ts`**
   - Change `GET /entitlement-keys` permission middleware from `requireStaffCan("prices.manage")` to `requireStaffCan("customers.read")`. Keep `POST /entitlement-keys` and `PUT /entitlements` on `requireStaffCan("prices.manage")`.

### Created / Modified Test Files
9. **`src/modules/platform/admin/overview.repository.test.ts`** (modified) — Add `listSubscriptions` unit tests for `tenant { id, name, kind }` (`business` & `personal`), `billingInterval`, single batched `tenantRepository.findCoreByIds` call with deduplicated IDs, empty page (0 batch calls), and PD-3 missing-tenant Data Integrity Anomaly (asserts `logger.error` called with `{ subscriptionId, tenantId }` and throws `AppError("INTERNAL_ERROR", 500)` rather than fabricating a tenant).
10. **`src/modules/platform/admin/admin.repository.test.ts`** (modified) — Add unit tests for:
    - `listPlatformAudit` and `listTenantAudit` `actorName` enrichment across staff, user, api_key, system, deleted_user (preserving `actorSnapshot`), missing lookup, empty page, and single-batch-per-table verification.
    - `listCustomers` `personal_free` resolution:
      - Free personal tenant (no subscriptions) → `plans` has `personal_free` (`شخصي مجاني`).
      - Multiple free personal tenants on one page → `findDisplayByCode("personal_free")` called only once.
      - Live paid Plus/Pro personal tenant (`active` / `past_due` / `restricted` / `suspended`) → shows paid plan, no `personal_free`, no `personal_free` lookup when none needed.
      - **PD-2 Option B:** Personal tenant with a historical `cancelled` Plus/Pro subscription (and no live personal sub) → `plans` shows `personal_free` (`شخصي مجاني`) as the current plan (not the cancelled paid plan).
      - Business tenant (no subscriptions or cancelled) → never receives `personal_free`.
    - `getCustomerProfile` `personal_free` resolution:
      - Free personal tenant (no subscriptions) → `subscriptions` contains `{ product: "personal", plan: { id, code: "personal_free", name: "شخصي مجاني" }, status: "active" }`.
      - Live paid Plus/Pro personal tenant → shows paid plan only, no `personal_free`.
      - **PD-2 Option B:** Personal tenant with a historical `cancelled` Plus/Pro subscription (and no live personal sub) → `subscriptions` contains **two** `product: "personal"` entries: the synthetic `active` `personal_free` entry AND the retained historical `cancelled` Plus/Pro entry (unchanged).
      - Business tenant → never receives `personal_free`.
11. **`src/modules/identity/audit/audit.service.test.ts`** (modified) — Update `fakeRepository` mock to satisfy `findUserNamesByIds` on `AuditRepository`, and add unit tests for `findUserNamesByIds`, `findStaffNamesByIds` deduplication, and `toAdminAuditLogItem`.
12. **`src/modules/catalog/entitlement-keys/entitlement-key.routes.test.ts`** (created) — Route-level Supertest tests verifying `GET /admin/v1/catalog/entitlement-keys`, `POST /admin/v1/catalog/entitlement-keys`, and `PUT /admin/v1/catalog/entitlements` across `super_admin`, `support`, `sales`, `finance`, `deliverability`, unauthenticated (`401`), and customer JWT (`403`).

### Documentation & Postman Deliverables (Stage 2 Only)
13. **`docs/postman/Mail-Real all team.postman.json`** (modified in Stage 2) — Add/update saved 200 response examples for the 6 affected admin endpoints (including PD-2 Option B example documentation for free & cancelled-paid personal accounts) and note `customers.read` on `List Entitlement Keys`, validated as valid JSON.
14. **`AGENT/PR/admin-console-gaps.md`** (created in Stage 2) — Standardized 10-section PR description.
15. **`AGENT/features/admin-console-gaps/IMPLEMENTATION_REPORT.md`** (created in Stage 2) — Full implementation report with all mandatory history sections.
16. **`AGENT/features/admin-console-gaps/HANDOFF.md`** (updated in Stage 1 and Stage 2).
17. **`AGENT/project-context/API_ARCHITECTURE.md`** (updated in Stage 2 to reflect the admin endpoint response contracts and `GET /admin/v1/catalog/entitlement-keys` permission).

---

## 6. Integrations and Dependencies

- **Module boundaries (Zero Circular Dependencies):**
  - `platform/admin/overview.repository.ts` → `identity/index.ts` (`tenantRepository`), `billing/index.ts` (`subscriptionRepository`), `catalog/index.ts` (`planRepository`), `core/errors/app-error.ts`, `core/logger/logger.ts` — **zero new cross-module edges**.
  - `platform/admin/admin.repository.ts` → `identity/index.ts` (`auditRepository`, `toAdminAuditLogItem`, `AdminAuditLogItem`, `ListAdminAuditLogsResult`, `tenantRepository`, `userRepository`), `billing/index.ts`, `catalog/index.ts` (`planRepository`) — **all already imported** (`audit/index.ts` already does `export * from "./audit.repository.js"`, re-exported by `identity/index.ts`).
  - `catalog/entitlement-keys/entitlement-key.routes.ts` → `core/auth/staff-auth.ts` (`requireStaffCan`) — **already imported**.
- **Verification:** `npm run check:circular` must report `0` circular dependencies after implementation.
- **External integrations / queues / workers:** None affected.

---

## 7. Database and Prisma Schema Changes

**None.** No Prisma schema files, migrations, generated columns, CHECK constraints, indexes, or seed files need to be created or modified.
- `subscriptions.billing_interval`, `subscriptions_tenant_id_fkey` (`ON DELETE RESTRICT ON UPDATE RESTRICT`), `tenants.name`, `tenants.kind`, `staff_users.full_name`, `users.full_name`, `plans.code`, `plans.name_ar`, and `entitlement_keys` already exist in the schema and migrations.
- Therefore, no `prisma migrate`, `prisma generate`, or `db:seed` operations are required.

---

## 8. API Endpoints and Validation Changes

No request schemas (params/query/body) or URL paths change. All response payload changes are strictly **additive** (with PD-2 Option B explicitly defined for cancelled personal subscriptions):

| Method | Full Mounted Path | Auth / Permission | Response / Behavior Change |
|---|---|---|---|
| `GET` | `/admin/v1/billing/subscriptions` | `requireStaff`, `requireStaffRole("super_admin", "finance")` | Each item in `data[]` adds `tenant: { id, name, kind: "business" \| "personal" }` and `billingInterval: "monthly" \| "yearly"`. `tenantId` and all other fields stay unchanged. Missing tenant reference fails with `500 INTERNAL_ERROR` (Data Integrity Anomaly). |
| `GET` | `/admin/v1/audit` | `requireStaff`, `requireStaffCan("audit.read")` | Each item in `data[]` adds `actorName: string \| null`. `actorSnapshot` and all other fields stay unchanged. |
| `GET` | `/admin/v1/customers/:tenantId/audit` | `requireStaff`, `requireStaffCan("audit.read")` | Each item in `data[]` adds `actorName: string \| null`. `actorSnapshot` and all other fields stay unchanged. |
| `GET` | `/admin/v1/customers` | `requireStaff`, `requireStaffCan("customers.read")` | For `kind === "personal"` tenants with no live personal subscription (`active \| past_due \| restricted \| suspended`), `plans[]` includes `{ product: "personal", code: "personal_free", name: "شخصي مجاني" }` as the current personal plan (even if a historical `cancelled` paid personal subscription exists). |
| `GET` | `/admin/v1/customers/:tenantId` | `requireStaff`, `requireStaffCan("customers.read")` | For `kind === "personal"` tenants with no live personal subscription, `subscriptions[]` includes `{ product: "personal", plan: { id, code: "personal_free", name: "شخصي مجاني" }, status: "active" }` as the current free plan. Any historical `cancelled` paid personal subscription is retained untouched with `status: "cancelled"`, so `subscriptions[]` may contain two `product: "personal"` entries (active `personal_free` + historical `cancelled` paid plan). |
| `GET` | `/admin/v1/catalog/entitlement-keys` | `requireStaff`, `requireStaffCan("customers.read")` *(was `prices.manage`)* | Now returns `200` for `super_admin`, `support`, and `sales` (`403` for `finance`, `deliverability`). Response shape unchanged. |
| `POST` | `/admin/v1/catalog/entitlement-keys` | `requireStaff`, `requireStaffCan("prices.manage")` | Unchanged (`super_admin` only; `403` for `support` and `sales`). |
| `PUT` | `/admin/v1/catalog/entitlements` | `requireStaff`, `requireStaffCan("prices.manage")` | Unchanged (`super_admin` only; `403` for `support` and `sales`). |

### 8.1 Key Response Examples

**`GET /admin/v1/billing/subscriptions` item shape:**
```json
{
  "id": "sub-uuid",
  "tenantId": "tenant-uuid",
  "tenant": { "id": "tenant-uuid", "name": "شركة النيل", "kind": "business" },
  "product": "workspace",
  "plan": { "id": "plan-uuid", "code": "business", "name": "بيزنس" },
  "billingInterval": "yearly",
  "status": "active",
  "currentPeriodStart": "2026-01-01T00:00:00.000Z",
  "currentPeriodEnd": "2027-01-01T00:00:00.000Z",
  "autoRenew": true,
  "cancelAtPeriodEnd": false,
  "seatCount": 10
}
```

**`GET /admin/v1/customers/:tenantId` — Personal account with historical cancelled Plus subscription (PD-2 Option B):**
```json
{
  "tenant": { "id": "tenant-uuid", "name": "منى علي", "kind": "personal", "status": "active", "createdAt": "2026-05-01T00:00:00.000Z" },
  "subscriptions": [
    {
      "product": "personal",
      "plan": { "id": "plan-free-uuid", "code": "personal_free", "name": "شخصي مجاني" },
      "status": "active"
    },
    {
      "product": "personal",
      "plan": { "id": "plan-plus-uuid", "code": "personal_plus", "name": "شخصي بلس" },
      "status": "cancelled"
    }
  ]
}
```
*(For a free personal account that never upgraded, `subscriptions` contains only the `personal_free` `active` entry; in `GET /admin/v1/customers`, both cases show `plans: [{ "product": "personal", "code": "personal_free", "name": "شخصي مجاني" }]`.)*

---

## 9. Authentication, Authorization, Security, and Tenant Isolation

- **Authentication:** Every affected endpoint stays behind router-level + route-level `requireStaff` (verifies `STAFF_JWT_SECRET`, active staff status, mandatory 2FA, forced password change guard; rejects customer JWTs with `403` and missing/invalid tokens with `401`).
- **Authorization:**
  - `GET /admin/v1/catalog/entitlement-keys` moves from `prices.manage` to `customers.read`, exposing only global catalog key metadata (`key`, `valueType`, `unit`, `descriptionAr` — no secrets, no customer PII, no prices/margins). Write endpoints (`POST /entitlement-keys`, `PUT /entitlements`) stay locked to `prices.manage` (`super_admin` only).
  - `GET /admin/v1/audit` and `GET /admin/v1/customers/:tenantId/audit` remain locked to `audit.read` (`super_admin` only). Customer-facing `GET /api/v1/audit` continues to hide non-session staff identity (R21).
  - `GET /admin/v1/billing/subscriptions` remains locked to `super_admin` and `finance`.
  - `GET /admin/v1/customers` and `GET /admin/v1/customers/:tenantId` remain locked to `customers.read` (`super_admin`, `support`, `sales`), with `recentInvoices` and `openTickets` continuing their per-permission gating.
- **Tenant Isolation:**
  - `GET /admin/v1/customers/:tenantId/audit` verifies tenant existence (`404 NOT_FOUND` if unknown) and queries `auditRepository.list(tenantId, query)` scoped strictly to that `tenantId`.
  - `GET /admin/v1/customers/:tenantId` returns `404 NOT_FOUND` for unknown `tenantId`.
  - No client-supplied actor, role, or ownership fields are trusted.
- **Sensitive Data Hygiene:** Batch name lookups select **only** `{ id, fullName }` (never `email`, `phone`, `passwordHash`, `twofaSecretEnc`, or tokens) and tenant lookups select **only** `{ id, name, kind }`. Data Integrity Anomaly logs record only `{ subscriptionId, tenantId }`.

---

## 10. Concurrency Risks, Invariants, Locking (`L1` → `L8`), Constraints, and Retry Strategy

- **Read-only operations only:** All four fixes modify strictly read-only `GET` endpoints (plus one read-only route authorization guard). No shared mutable rows are written, no transactions or `SELECT ... FOR UPDATE` row locks (`L1` → `L8`) are required, and no new race conditions are introduced.
- **Referential integrity invariant (PD-3):** `subscriptions_tenant_id_fkey` (`ON DELETE RESTRICT ON UPDATE RESTRICT`) and the single-transaction final purge (`wire-retention-deps.ts`) ensure every committed `subscriptions` row has a matching `tenants` row. If a cross-query purge race on a 5-year-old deleted tenant or DB corruption causes a missing tenant during page hydration, `OverviewRepository.listSubscriptions` fails closed with `logger.error` + `AppError("INTERNAL_ERROR", 500)` rather than fabricating invalid domain values (`kind: ""`); a client retry succeeds cleanly once the atomic purge is already visible to both queries.
- **Audit actor lookup consistency:** A staff/user row renamed concurrently during an audit read reflects its committed `fullName`; an unexpectedly missing ID returns `actorName: null` safely without crashing the audit view.

---

## 11. Error Handling, Logging, and Background-Job Behavior

- **Error handling:** Preserves existing `AppError` / central error handler behavior (`401`, `403`, `404`, `422`, `500`).
  - **PD-3 anomaly:** Missing tenant on `GET /admin/v1/billing/subscriptions` logs `logger.error({ subscriptionId, tenantId }, "Subscription references missing tenant")` and throws `new AppError("INTERNAL_ERROR", 500)`.
  - **Missing `personal_free` catalog seed:** Logs `logger.warn({ code: "personal_free" }, "Catalog plan personal_free not found")` without fabricating an empty-ID plan.
- **Logging & Audit:** Preserves existing `staff.customer_profile_read` Redis-throttled audit logging on `GET /admin/v1/customers/:tenantId`. No sensitive fields logged.
- **Background jobs / events:** None affected.

---

## 12. Automated Testing Strategy

All permitted offline checks will run in Stage 2:
1. **Unit tests (Jest):**
   - `src/modules/platform/admin/overview.repository.test.ts`:
     - `listSubscriptions` returns `tenant: { id, name, kind }` (`business` & `personal`) and `billingInterval` (`monthly` & `yearly`), calls `tenantRepository.findCoreByIds` once per page with deduplicated tenant IDs, and skips tenant lookup on empty pages.
     - **PD-3 anomaly test:** when `tenantRepository.findCoreByIds` does not return the subscription's tenant, `listSubscriptions` logs via `logger.error` with `{ subscriptionId, tenantId }` and rejects with `AppError("INTERNAL_ERROR", 500)` (never returns `kind: ""`).
   - `src/modules/platform/admin/admin.repository.test.ts`:
     - `listPlatformAudit` and `listTenantAudit` populate `actorName` for `staff` rows, `user` rows, `null` for `api_key`, `null` for `system`, `null` (with `actorSnapshot` intact) for `deleted_user`, `null` when an ID is not found; verify single batched call per actor table per page and 0 calls when absent.
     - `listCustomers`:
       - Free personal tenant (no subscriptions) → `plans` includes `personal_free` (`شخصي مجاني`); multiple free personal tenants on a page trigger only 1 `findDisplayByCode("personal_free")` call.
       - Paid live Plus/Pro personal tenant (`active`, `past_due`, `restricted`, `suspended`) → shows paid plan only, no `personal_free` added, skips `personal_free` lookup when no personal tenant needs it.
       - **PD-2 Option B:** Personal tenant with a historical `cancelled` Plus/Pro subscription (no live personal sub) → `plans` shows `personal_free` (`شخصي مجاني`) as the current plan (not the cancelled paid plan).
       - Business tenant (no sub or cancelled) → never receives `personal_free`.
     - `getCustomerProfile`:
       - Free personal tenant (no subscriptions) → `subscriptions` contains `{ product: "personal", plan: { id, code: "personal_free", name: "شخصي مجاني" }, status: "active" }`.
       - Paid live Plus/Pro personal tenant → shows paid plan only, no `personal_free`.
       - **PD-2 Option B:** Personal tenant with a historical `cancelled` Plus/Pro subscription (no live personal sub) → `subscriptions` contains **two** `product: "personal"` entries: synthetic `active` `personal_free` (first) AND retained historical `cancelled` Plus/Pro (unchanged).
       - Business tenant → never receives `personal_free`.
   - `src/modules/identity/audit/audit.service.test.ts`:
     - Unit tests for `PrismaAuditRepository.findUserNamesByIds`, `findStaffNamesByIds` deduplication, and `toAdminAuditLogItem`, plus regression verification of existing `AuditService.list` (R21 customer privacy).
   - `src/modules/catalog/entitlement-keys/entitlement-key.routes.test.ts` (new):
     - Supertest route tests verifying `support` and `sales` get `200` on `GET /admin/v1/catalog/entitlement-keys` and `403` on `POST /admin/v1/catalog/entitlement-keys` and `PUT /admin/v1/catalog/entitlements`; `super_admin` gets `200`/`201`/`204`; `finance` and `deliverability` get `403` on all three; unauthenticated gets `401`; customer JWT gets `403`.
2. **Static & regression checks:**
   - `npm run check:circular` (must be `0` cycles)
   - `npm run typecheck`
   - `npx eslint` on all touched/created files
   - Targeted Jest regression across `src/modules/platform/admin`, `src/modules/identity/audit`, `src/modules/identity/tenants`, `src/modules/catalog/plans`, `src/modules/catalog/entitlement-keys`, `src/core/auth/permissions.test.ts`
   - JSON parse validation of `docs/postman/Mail-Real all team.postman.json`
3. **Not applicable / Not executed in Stage 2:**
   - No DB migrations or Prisma generation needed (Pre-PR Verification Gate: Not Applicable).
   - Live HTTP E2E against running DB (Stage 4) will not be run unless separately authorized.

---

## 13. Documentation Deliverables (Stage 2)

1. **`docs/postman/Mail-Real all team.postman.json`** — Update the 6 existing admin requests with accurate 200 example responses (including free personal & PD-2 Option B cancelled-paid personal profile examples, plus `customers.read` note on `List Entitlement Keys`), preserving all unrelated entries and validating JSON.
2. **`AGENT/PR/admin-console-gaps.md`** — 10-section PR description (no links to `IMPLEMENTATION_PLAN.md`), explicitly documenting PD-2 Option B (two personal entries in Profile for historical cancelled paid + active `personal_free`) and PD-3 Data Integrity Anomaly handling.
3. **`AGENT/features/admin-console-gaps/IMPLEMENTATION_REPORT.md`** — Complete report including all 4 mandatory history sections.
4. **`AGENT/features/admin-console-gaps/HANDOFF.md`** — Updated after Stage 2 completion.
5. **`AGENT/project-context/API_ARCHITECTURE.md`** — Brief note on the updated `/admin/v1` responses and `GET /admin/v1/catalog/entitlement-keys` permission.

---

## 14. Implementation Order and Dependencies

*(Begins ONLY after explicit Stage 1 approval and creating the user-named feature branch from freshly fetched `origin/main`.)*

1. **Identity & Catalog repository helpers (no cross-module deps):**
   - Add `TenantRepository.findCoreByIds` (`kind: TenantKind`) in `src/modules/identity/tenants/tenant.repository.ts`.
   - Add `AdminAuditLogItem`, `ListAdminAuditLogsResult`, `findUserNamesByIds`, deduplication in `findStaffNamesByIds`, and `toAdminAuditLogItem` in `src/modules/identity/audit/audit.repository.ts`.
   - Add `PlanRepository.findDisplayByCode` in `src/modules/catalog/plans/plan.repository.ts`.
2. **Admin & Catalog route/service/repository wiring:**
   - Update `overview.service.ts` and `overview.repository.ts` (Gap 1: `tenant { id, name, kind: TenantKind }` + `billingInterval` + PD-3 Data Integrity Anomaly check).
   - Update `admin.repository.ts` and `admin.service.ts` (Gap 2: `actorName` on both audit lists; Gap 3 + PD-2 Option B: `LIVE_PERSONAL_SUBSCRIPTION_STATUSES` check, `personal_free` in `listCustomers` and alongside retained `cancelled` paid rows in `getCustomerProfile`).
   - Update `entitlement-key.routes.ts` (Gap 4: `requireStaffCan("customers.read")` on `GET /entitlement-keys`).
3. **Tests:**
   - Update `overview.repository.test.ts`, `admin.repository.test.ts`, `audit.service.test.ts`.
   - Add `entitlement-key.routes.test.ts`.
4. **Offline verification:**
   - Run targeted Jest suites, `npm run check:circular`, `npm run typecheck`, `npx eslint`.
5. **Documentation & Postman:**
   - Update `docs/postman/Mail-Real all team.postman.json` and validate JSON.
   - Write `AGENT/PR/admin-console-gaps.md`, `AGENT/features/admin-console-gaps/IMPLEMENTATION_REPORT.md`, update `AGENT/project-context/API_ARCHITECTURE.md`, and update `AGENT/features/admin-console-gaps/HANDOFF.md`.
6. **Hard stop before Stage 3** (no commit, no push).

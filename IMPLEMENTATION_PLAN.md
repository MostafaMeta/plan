# Implementation Plan — Admin Console API Gaps

**Feature Folder:** `AGENT/features/admin-console-gaps/`
**Status:** Stage 1 — Awaiting Explicit Approval (All Decisions Confirmed & Verified)
**Base Branch Target (for Stage 2):** `origin/main` (currently `5dfd13c`, to be re-fetched upon Stage 1 approval)
**Affected Modules:** `src/modules/platform/admin`, `src/modules/identity/audit`, `src/modules/identity/tenants`, `src/modules/billing/subscriptions`, `src/modules/catalog/plans`, `src/modules/catalog/entitlement-keys`

---

## 1. Scope, Requirements, and Acceptance Criteria

### 1.1 Background & Problem Statement
Connecting the admin console on 20 Dec revealed four API gaps on `main`:
1. **`GET /admin/v1/billing/subscriptions`** omits customer metadata (`tenant`) and `billingInterval`, forcing the UI to display a raw tenant UUID and guess monthly vs yearly from the period length (Design 11.10 shows customer name and billing interval).
2. **`GET /admin/v1/audit` and `GET /admin/v1/customers/:tenantId/audit`** return only raw actor IDs (`actorStaffId`, `actorUserId`, `actorApiKeyId`), so the activity log cannot display who performed each action (Designs 11.3 and 11.11 / BRD §16 require every action to be shown under the actor's name).
3. **`GET /admin/v1/customers` and `GET /admin/v1/customers/:tenantId`** populate `plans` / `subscriptions` strictly from returned `subscriptions` rows, so a personal account with no live personal subscription (free account, or one whose paid subscription was cancelled) does not show `personal_free` — whereas `GET /api/v1/me` already resolves a personal tenant with no live personal subscription to `personal_free`.
4. **`GET /admin/v1/catalog/entitlement-keys`** requires `prices.manage` (`super_admin` only), so `support` and `sales` (who hold `customers.read` and can open customer profiles) receive `403 FORBIDDEN` and fall back to raw entitlement keys instead of Arabic labels and units.

### 1.2 Requirements
1. **`GET /admin/v1/billing/subscriptions`:** Each item adds `tenant: { id, name, kind }` (where `kind` is strictly `TenantKind = "business" | "personal"`, read with one batch query per page) and `billingInterval` (from the subscription row), while keeping existing fields (including `tenantId`) intact. Missing tenant references are treated as a Data Integrity Anomaly (structured `logger.error` + `500 INTERNAL_ERROR`).
2. **`GET /admin/v1/audit` and `GET /admin/v1/customers/:tenantId/audit`:** Each row adds `actorName: string | null` (the staff member's or user's `fullName`; `null` for `api_key`, `system`, and `deleted_user`), read with parallel batched per-page lookups (`staff_users` and `users`, no per-row queries). For `deleted_user` rows, `actorType` takes strict precedence over any residual `actorStaffId` or `actorUserId` (no lookup attempted, `actorName: null`, and `actorSnapshot` preserved verbatim).
3. **`GET /admin/v1/customers` and `GET /admin/v1/customers/:tenantId` (Confirmed PD-2 Option B, PD-4 Active Catalog Enforcement, & Case B Live Status Alignment):**
   - A `personal` tenant's live personal subscription status set is aligned with the authoritative schema (`subscriptions.live_key`), `entitlement.repository.ts`, and `GET /api/v1/me` (`me.repository.ts`): **`trialing | active | past_due | restricted | suspended`**.
   - Whenever a `personal` tenant has **no live personal subscription** (e.g., no subscription rows, only `ended` rows, or only a historical `cancelled` paid row), the required active catalog plan `personal_free` (`isActive === true`, with valid non-empty `id`, `code`, and `nameAr`) is resolved:
     - In **`GET /admin/v1/customers`** (`plans[]`): shows `{ product: "personal", code: "personal_free", name: "شخصي مجاني" }` as the current personal plan (replacing any historical `cancelled` personal row in the status-less `plans[]` summary without modifying DB rows).
     - In **`GET /admin/v1/customers/:tenantId`** (`subscriptions[]`): includes the synthetic `{ product: "personal", plan: { id, code: "personal_free", name: "شخصي مجاني" }, status: "active" }` entry as the current free plan. Any historical `cancelled` paid Plus/Pro subscription returned by `findEligibleByTenantIds` is **retained unchanged** with its actual `status: "cancelled"` for historical visibility — so the Profile `subscriptions[]` array may contain **two** `product: "personal"` entries (the synthetic `active` `personal_free` current plan first, followed by the historical `cancelled` paid subscription).
   - If the `personal_free` catalog plan is missing, inactive (`isActive !== true`), or lacks valid metadata (`id`, `code`, `nameAr`), treat this as a **Catalog Configuration / Data Integrity Problem**: log structured `logger.error` and fail closed with `AppError("INTERNAL_ERROR", 500)` consistently in both Customers List and Customer Profile — never silently omit `personal_free`, never return an incomplete `200`, never fabricate an ID/record, and never auto-activate/modify the catalog.
   - Never modify, delete, reactivate, or otherwise mutate any historical `cancelled` subscription row.
4. **`GET /admin/v1/catalog/entitlement-keys`:** Readable with `customers.read` (`super_admin`, `support`, `sales`). `POST /admin/v1/catalog/entitlement-keys` and `PUT /admin/v1/catalog/entitlements` remain gated by `prices.manage` (`super_admin` only).

### 1.3 Acceptance Criteria
1. Every item returned by `GET /admin/v1/billing/subscriptions` includes `tenant: { id, name, kind }` (`kind: "business" | "personal"`) and `billingInterval`, with zero per-row tenant queries (at most 1 batched tenant query per page). Missing tenant references log structured `logger.error({ subscriptionId, tenantId }, ...)` and throw `AppError("INTERNAL_ERROR", 500)` — never `tenant: null`, never fabricated tenant fields, never `kind: ""`.
2. Both `GET /admin/v1/audit` and `GET /admin/v1/customers/:tenantId/audit` populate `actorName` with the staff member's `fullName` for `staff` rows, the user's `fullName` for `user` rows, and `null` for `api_key`, `system`, and `deleted_user` rows (even if a `deleted_user` row retains a residual `actorStaffId` or `actorUserId`, with no lookup attempted for `deleted_user` rows and `actorSnapshot` preserved verbatim), using parallel batched lookups per page (`staff_users` + `users`).
3. A personal account with no live personal subscription (`trialing | active | past_due | restricted | suspended`) shows the active catalog plan `personal_free` (`شخصي مجاني`) in `GET /admin/v1/customers` (`plans`) and `GET /admin/v1/customers/:tenantId` (`subscriptions`, `product: "personal"`, `status: "active"`); a Plus or Pro account with a live subscription (`trialing | active | past_due | restricted | suspended`) shows its paid plan without synthesizing `personal_free`; a personal account with only a historical `cancelled` Plus/Pro subscription shows `personal_free` in `GET /admin/v1/customers` (`plans`) AND shows **both** the synthetic `active` `personal_free` entry and the retained historical `cancelled` Plus/Pro entry in `GET /admin/v1/customers/:tenantId` (`subscriptions`). If `personal_free` is missing or inactive in the catalog, both endpoints log structured `logger.error` and return `500 INTERNAL_ERROR` (never an incomplete `200`).
4. `support` and `sales` receive `200` on `GET /admin/v1/catalog/entitlement-keys` and still receive `403` on `POST /admin/v1/catalog/entitlement-keys` and `PUT /admin/v1/catalog/entitlements` (`super_admin` gets `200`/`201`/`204`; `finance` and `deliverability` get `403` on all three).
5. Unit and route-level tests cover all four fixes, PD-1 `deleted_user` precedence, PD-2 Option B, PD-3 anomaly handling, PD-4 active/missing/inactive catalog plan handling, and Case B `trialing` alignment; the Postman collection examples in `docs/postman/Mail-Real all team.postman.json` are updated and validated as valid JSON.

### 1.4 Out of Scope
- Any database schema or Prisma migration changes (all needed columns and FK constraints already exist).
- Changes to the customer-facing `GET /api/v1/audit` response contract (R21 privacy rules remain untouched).
- Changes to `STAFF_PERMISSIONS_MATRIX` in `src/core/auth/permissions.ts` (`super_admin`, `support`, and `sales` already hold `customers.read`).
- Any mutations to historical `cancelled` subscriptions or automatic catalog mutations.
- Any frontend changes.

---

## 2. Review Findings and Relevant BRD / Schema Lesson References

### 2.1 BRD & Design References
- **BRD §5.2 (Meta Software Staff Roles):** Defines the 5 staff roles (`super_admin`, `support`, `finance`, `deliverability`, `sales`). `support` and `sales` can view customer accounts (`customers.read`); only `super_admin` can manage pricing/catalog (`prices.manage`).
- **BRD §16 (Super Admin Console):** States "وكل فعل فيها يُسجَّل باسم من نفّذه" ("every action in it is logged under the name of who performed it"), and describes Customers (profile + current plan), Subscriptions (all subscriptions & status), and Activity Log.
- **BRD §14.1 / D-17 (`personal_free`):** Personal accounts start on the free tier (`personal_free`, `شخصي مجاني`) with no paid subscription row until upgraded to `personal_plus` or `personal_pro`.
- **Designs referenced by task:** `11.2`, `11.3`, `11.10`, `11.11`.

### 2.2 Schema Lessons, Prisma Schema & Referential Integrity Review (PD-3 & `trialing` Evidence)
- **`prisma/schema/billing.prisma` (`Subscription`, lines 1–9, 105–128):**
  - `SubscriptionStatus` enum: `trialing | active | past_due | restricted | suspended | cancelled | ended`.
  - `Subscription.tenantId` is **non-nullable** `String @map("tenant_id") @db.Char(36)`.
  - `Subscription.status` is `SubscriptionStatus @default(trialing)` (line 113) with **no** DB `CHECK` constraint prohibiting `(product = 'personal', status = 'trialing')`.
  - `Subscription.billingInterval` is `BillingInterval @default(yearly) @map("billing_interval")` (`monthly | yearly`). `SubscriptionRepository.listForAdmin` (`subscription.repository.ts:222`) already selects `billingInterval: true`.
  - `billing.prisma` intentionally omits a Prisma `@relation` field to `Tenant` to keep multi-file module schemas decoupled, **but the database enforces a strict Foreign Key constraint**.
- **`prisma/schema/identity.prisma` (`Tenant`, `TenantKind`, `User`, `StaffUser`, `AuditLog`):**
  - `TenantKind` enum (`identity.prisma:1-4`): strictly `business | personal` (non-nullable on `Tenant.kind`, line 94). `Tenant.name` is non-nullable `VarChar(120)` (line 95).
  - `users.full_name`, `staff_users.full_name` are non-nullable.
  - `audit_log` (Schema Lesson §7 / lines 875–940) has `actor_user_id`, `actor_staff_id`, `actor_api_key_id`, `actor_type`, `actor_snapshot` and CHECK constraint `audit_log_at_most_one_actor_chk`. Append-only (`2` year retention).
- **Database Foreign Key Constraint for `subscriptions.tenant_id` (PD-3 Evidence):**
  - **`prisma/migrations/20261021160000_billing_init/migration.sql:189`:**
    ```sql
    ALTER TABLE `subscriptions`
      ADD CONSTRAINT `subscriptions_tenant_id_fkey`
      FOREIGN KEY (`tenant_id`) REFERENCES `tenants`(`id`)
      ON DELETE RESTRICT ON UPDATE RESTRICT;
    ```
  - **Later migration check:** Inspected every migration touching `subscriptions` (`20261109120000_billing_checkout`, `20261220120000_encrypt_kashier_card_token`, `20261231120000_workspace_gaps_and_content_s3_key`). None drops or modifies `subscriptions_tenant_id_fkey`.
  - **Tenant Deletion & Purge Lifecycle Verification:**
    - Account deletion (`changeStatus(..., to: "deleted")`) is a soft status transition (`tenants.status = 'deleted'`); the `tenants` row remains present for the 5-year retention period (`retention.deleted_account_years`).
    - The only workflow that physically deletes a `tenants` row is `runFinalDeletedAccountPurge` (`src/apps/wire-retention-deps.ts:316-455`), which executes inside a **single atomic `db.$transaction`**:
      - Step 2 (`wire-retention-deps.ts:406` → `purgeTenantInvoicesAndSubscriptionsForFinalPurgeInTx` in `src/modules/billing/final-purge.repository.ts:68-95`): executes `DELETE FROM subscriptions WHERE tenant_id = ?` (after deleting `subscription_plan_history`, `invoices`, and `subscription_addons`).
      - Step 6 (`wire-retention-deps.ts:443` → `purgeTenantIdentityRowsInTx` in `src/modules/identity/tenants/tenant-final-purge.repository.ts:214`): executes `DELETE FROM tenants WHERE id = ?` last in the same transaction.
  - **PD-3 Conclusion:** A `subscriptions` row without a matching `tenants` row is **impossible in any valid committed database state**. Any missing tenant during hydration is a **Data Integrity Anomaly** (corrupted DB / disabled FK checks / extreme cross-query purge race) and must fail closed (`logger.error` + `AppError("INTERNAL_ERROR", 500)`).
- **`subscriptions.live_key` & Authoritative Live Status Investigation (`trialing` — Case B Conclusion):**
  - **Production creation/transition audit (exhaustive across `src/` and `prisma/`):**
    - Personal signup (`src/modules/identity/personal/personal.repository.ts:575-655`) and viewer-to-personal conversion (`personal.repository.ts:996-1036`) create **no** `subscriptions` row at all (even for Plus/Pro signup, only a `BillingProfile` is created prior to checkout).
    - Paid subscription activation (`src/modules/billing/kashier-webhooks/kashier-webhook.jobs.ts:1920-1937`) creates new `subscriptions` rows with `status: "active" as const` (`line 1925`), as do custom offers (`kashier-webhook.jobs.ts:1300-1311`, `workspace`) and demo seeds (`prisma/seed/demo.seed.ts:100-112`, `workspace`).
    - Status transitions (`dunning.service.ts`, `billing.jobs.ts`, `account.repository.ts`) transition only to `past_due`, `restricted`, `suspended`, `cancelled`, or `ended`.
    - No current production workflow creates or transitions a Personal subscription to `trialing`.
  - **Schema, DB constraint & cross-module comparison:**
    - `prisma/schema/billing.prisma:113`: `status SubscriptionStatus @default(trialing)` — no DB `CHECK` constraint forbids `(product = 'personal', status = 'trialing')`.
    - `prisma/migrations/20261021160000_billing_init/migration.sql:18-22` (`subscriptions.live_key` generated column & `UNIQUE INDEX subscriptions_live_key_uq`): defines live subscriptions as `IF(status IN ('trialing', 'active', 'past_due', 'restricted', 'suspended'), CONCAT(tenant_id, ':', product), NULL)`.
    - `src/modules/billing/entitlements/entitlement.repository.ts:44`: queries `status: { in: ["trialing", "active", "past_due", "restricted", "suspended"] }`.
    - `src/modules/identity/me/me.repository.ts:66-72` (`GET /api/v1/me` — the exact reference cited by Requirement 3): defines `LIVE_SUBSCRIPTION_STATUSES = ["trialing", "active", "past_due", "restricted", "suspended"]`.
    - `src/modules/billing/kashier-webhooks/kashier-webhook.jobs.ts:1910-1934`: explicitly maintains legacy support for upgrading a pre-existing `status: "trialing"` row to `"active"`.
    - *(Note: `payment.repository.ts:7-13`'s `LIVE_SUBSCRIPTION_STATUSES` excludes `trialing` specifically for checkout's `SUBSCRIPTION_EXISTS` check so a trialing tenant can purchase a paid subscription, and `subscription.repository.ts:135` `findEligibleByTenantIds` currently filters `status: { notIn: ["ended", "trialing"] }`.)*
  - **Explicit Conclusion — Case B (`trialing` cannot be ruled out at the schema/legacy-data level):**
    - Because the schema allows `(product = 'personal', status = 'trialing')` (and defaults to `trialing`), `subscriptions.live_key` enforces uniqueness over `trialing`, `kashier-webhook.jobs.ts:1910` retains legacy `trialing` handling, and both `entitlement.repository.ts:44` and `GET /api/v1/me` (`me.repository.ts:66-72`) treat `trialing` as live, we **must not** introduce a conflicting narrower live-status set.
    - Align `LIVE_PERSONAL_SUBSCRIPTION_STATUSES` with the authoritative schema & `GET /me` definition: **`["trialing", "active", "past_due", "restricted", "suspended"]`**.
    - Update `SubscriptionRepository.findEligibleByTenantIds` (called **only** by `admin.repository.ts` — verified via full-repo search) to include `{ product: "personal", status: "trialing" }` alongside `{ status: { notIn: ["ended", "trialing"] } }` in the same single batched query so `workspace`/`send` behavior is untouched while any legacy/DB `trialing` personal row is visible and treated consistently with `GET /api/v1/me` and `entitlements_resolved`.
- **`prisma/schema/catalog.prisma` (`Plan`, `EntitlementKey`):**
  - `plans` has `@unique` `code` (`plans_code_uq`), `id`, `product`, `nameAr`, `nameEn`, `isActive`. Seeded in `prisma/seed/catalog.seed.ts:264` with `code: "personal_free"`, `product: "personal"`, `nameAr: "شخصي مجاني"`, `nameEn: "Personal Free"`, `isActive: true`.

### 2.3 Source Code & Repository Findings
1. **Git state:** Current local branch is `feat/frontend-api-bugs-pq-readiness` at `ac4feaa` (clean working tree; 11 existing stashes preserved untouched). `origin/main` is at `5dfd13c` (to be freshly fetched via `git fetch origin main` before branching in Stage 2).
2. **Subscriptions list (`overview.repository.ts:189-250`, `overview.service.ts:52-63`):**
   - `subscriptionRepository.listForAdmin` already returns `billingInterval`.
   - `overview.repository.ts` already imports `tenantRepository` from `../../identity/index.js`; adding `TenantRepository.findCoreByIds(tenantIds)` returning `Array<{ id: string; name: string; kind: TenantKind }>` adds zero new module dependency edges.
   - Error-handling convention verified in `src/modules/identity/tenants/tenant.repository.ts:26-50`: stored data integrity anomalies log via `logger.error({ ...ids }, "...")` and throw `new AppError("INTERNAL_ERROR", 500)`.
3. **Audit lists & `deleted_user` evidence (`audit.repository.ts`, `tenant-final-purge.repository.ts`, `admin.repository.ts:145-156`, `admin.service.ts:129-163`):**
   - `AuditRepository` already has `findStaffNamesByIds(staffIds)` (lines 672–683) used by customer-facing `AuditService.list()`.
   - `auditRepository.list()` is shared by 3 callers: (a) customer-facing `AuditService.list()`, (b) `AdminCustomerRepository.findLastBlockedFromStatus()`, and (c) `AdminCustomerRepository.listTenantAudit()`.
   - **`deleted_user` residual ID evidence:**
     - `stampDeletedUserActorInTx` (`audit.repository.ts:478-494`) sets `actor_type = 'deleted_user'`, writes `actor_snapshot`, and sets `actor_user_id = NULL`.
     - `anonymizeTenantAuditLogsInTx` (`tenant-final-purge.repository.ts:116-152`) sets `actor_type = 'deleted_user'` and `actor_snapshot = { deletedAt, anonymised: true }` on all tenant audit rows, clears `actor_user_id = NULL`, **and leaves `actor_staff_id` untouched** (`line 113`).
     - Therefore, a `deleted_user` row can carry a residual `actorStaffId` (or, in anomalous data, a residual `actorUserId`). Checking `actorType === "deleted_user"` FIRST — both when filtering batch lookup IDs (never attempting a lookup for `deleted_user` rows) and inside `toAdminAuditLogItem` (unconditionally returning `actorName: null` while preserving `actorSnapshot`) — guarantees `actorType` always takes precedence over residual actor IDs.
   - **Conditional repository lookup requirement:** In `attachActorNames`, each repository call (`auditRepository.findStaffNamesByIds(staffIds)` and `auditRepository.findUserNamesByIds(userIds)`) must be gated on its corresponding ID array being non-empty (`ids.length > 0 ? ... : Promise.resolve(new Map<string, string>())`), executing both in parallel via `Promise.all` when both are non-empty, and performing **zero repository method calls** (not merely zero DB queries) for any actor type absent from the page.
4. **Personal Free catalog plan lookup & `dedupeByProduct` inspection (`plan.repository.ts`, `admin.repository.ts:72-82,195-298`):**
   - `PlanRepository.findActiveByCode(code)` returns `QuotePlan` without `nameAr`/`nameEn`.
   - Adding `PlanRepository.findActiveDisplayByCode(code)` querying `client.plan.findFirst({ where: { code, isActive: true }, select: { id: true, code: true, nameAr: true, nameEn: true, isActive: true } })` enforces `isActive: true` directly in SQL while keeping `QuotePlan` unchanged.
   - `admin.repository.ts` wraps this in a shared helper `resolveRequiredPersonalFreePlan(context)` that validates the returned plan exists, `plan.isActive === true`, and `id`/`code`/`nameAr` are non-empty trimmed strings; otherwise logs structured `logger.error` and throws `new AppError("INTERNAL_ERROR", 500)` consistently in both `listCustomers` and `getCustomerProfile`.
   - **Exact `dedupeByProduct` implementation & PD-2 Option B preservation analysis (`admin.repository.ts:73-82`):**
     ```ts
     function dedupeByProduct<T extends { product: string }>(rows: T[]): T[] {
       const seen = new Set<string>();
       const out: T[] = [];
       for (const row of rows) {
         if (seen.has(row.product)) continue;
         seen.add(row.product);
         out.push(row);
       }
       return out;
     }
     ```
     - `dedupeByProduct` keeps strictly the **first** row per `row.product` from `subscriptionRows` (which `findEligibleByTenantIds` orders by `currentPeriodStart desc, id desc`) and **discards** every subsequent row sharing the same `product`.
     - **Impact 1 (Synthetic entry MUST bypass `dedupeByProduct`):** Because `dedupeByProduct` drops duplicate `product: "personal"` entries, inserting the synthetic `personal_free` row *before* `dedupeByProduct` would discard the historical `cancelled` paid personal subscription (or vice versa). Therefore, `dedupeByProduct(subscriptionRows)` must run strictly on the persisted DB rows first (retaining the historical `cancelled` paid row with its original `planId` and `status: "cancelled"`), and the synthetic `active` `personal_free` entry must be prepended **after** `dedupeByProduct` in `getCustomerProfile`.
     - **Impact 2 (Live vs cancelled shadowing edge case):** If a personal tenant ever had both a live personal row and a `cancelled` personal row whose `currentPeriodStart` was newer/equal, plain `dedupeByProduct` would pick the `cancelled` row first and drop the live row. Resolving `livePersonalSub = tenantSubs.find((s) => s.product === "personal" && LIVE_PERSONAL_SUBSCRIPTION_STATUSES.has(s.status))` explicitly and ensuring `livePersonalSub` is selected whenever present (leaving `dedupeByProduct` and all non-personal products `workspace`/`send` untouched) guarantees a `cancelled` row can neither shadow a live personal row nor be discarded when no live personal row exists.
5. **Entitlement-key route guard (`entitlement-key.routes.ts:12-19`, `permissions.ts:213-260`):**
   - Changing only `GET /entitlement-keys` from `requireStaffCan("prices.manage")` to `requireStaffCan("customers.read")` grants `200` to `super_admin`, `support`, and `sales`, while keeping `403` for `finance` and `deliverability`. `POST /entitlement-keys` and `PUT /entitlements` remain `requireStaffCan("prices.manage")` (`super_admin` only).
6. **Postman collection (`docs/postman/Mail-Real all team.postman.json`):**
   - All 6 endpoints already exist in the collection with `response: []` (0 saved examples).

---

## 3. Confirmed Requirements, Proposed Decisions, and Unresolved Questions

### 3.1 Confirmed Requirements & Decisions (All Resolved)
- **CR-1:** `GET /admin/v1/billing/subscriptions` items include `tenant: { id, name, kind: TenantKind }` (batched per page) and `billingInterval` (from subscription row), preserving `tenantId` and all existing fields.
- **CR-2 + PD-1 (Confirmed — Conditional Parallel Batch Lookup & `deleted_user` Precedence):**
  - Enrich `GET /admin/v1/audit` and `GET /admin/v1/customers/:tenantId/audit` (`AdminAuditLogItem`) with `actorName: string | null` using conditional repository batch lookups: call `auditRepository.findStaffNamesByIds(staffIds)` **only when `staffIds.length > 0`** (else resolve an empty `Map`) and call `auditRepository.findUserNamesByIds(userIds)` **only when `userIds.length > 0`** (else resolve an empty `Map`), executing both in parallel via `Promise.all` when both are non-empty (zero repository calls for absent actor types; zero per-row queries).
  - **`deleted_user` mandatory rule:** Any audit row with `actorType === "deleted_user"` MUST return `actorName: null` regardless of any residual `actorStaffId` or `actorUserId`; no name lookup is attempted for `deleted_user` rows; `actorSnapshot` is preserved verbatim.
  - Customer-facing `GET /api/v1/audit`, `auditRepository.record()`, and `AdminCustomerRepository.findLastBlockedFromStatus()` remain untouched.
- **CR-3 + PD-2 Option B (Confirmed) + Case B (`trialing` Live Status Alignment):**
  - Authoritative Personal live subscription status set: **`trialing | active | past_due | restricted | suspended`** (matching `subscriptions.live_key`, `entitlement.repository.ts:44`, and `GET /api/v1/me` `me.repository.ts:66-72`).
  - `SubscriptionRepository.findEligibleByTenantIds` returns `personal` `trialing` rows alongside all non-`ended`/non-`trialing` rows (`OR: [{ status: { notIn: ["ended", "trialing"] } }, { product: "personal", status: "trialing" }]`), preserving `workspace`/`send` behavior unchanged.
  - **`GET /admin/v1/customers/:tenantId` (Profile `subscriptions[]`):** Historical `cancelled` personal Plus/Pro subscriptions remain visible untouched with their actual `status: "cancelled"`. Whenever a `personal` tenant has **no live personal subscription**, also prepend the synthetic active `personal_free` entry (`{ product: "personal", plan: { id, code: "personal_free", name: "شخصي مجاني" }, status: "active" }`) so Profile may contain two `product: "personal"` entries (current active `personal_free` + historical `cancelled` paid plan).
  - **`GET /admin/v1/customers` (List `plans[]`):** Whenever a `personal` tenant has **no live personal subscription** (including when only a historical `cancelled` personal row exists), `plans[]` shows `{ product: "personal", code: "personal_free", name: "شخصي مجاني" }` as the current personal plan (omitting the historical `cancelled` personal row from the status-less `plans[]` summary while leaving DB rows and non-personal products untouched).
- **PD-3 (Confirmed — Missing Tenant Data Integrity Anomaly Handling):**
  - Keep `AdminSubscriptionListItem.tenant` strictly typed as `{ id: string; name: string; kind: TenantKind }`.
  - If a subscription's tenant is unexpectedly missing during hydration, log `logger.error({ subscriptionId: s.id, tenantId: s.tenantId }, "Subscription references missing tenant")` and throw `new AppError("INTERNAL_ERROR", 500)` so the central error handler returns a safe `500 INTERNAL_ERROR` response. Never return `tenant: null`, never manufacture a fallback tenant, never emit `kind: ""`.
- **PD-4 (Confirmed — Active `personal_free` Catalog Plan Enforcement & Failure Contract):**
  - `PlanRepository.findActiveDisplayByCode(code)` enforces `where: { code, isActive: true }` at the database query level and returns `{ id, code, nameAr, nameEn, isActive } | null`.
  - Both `listCustomers` and `getCustomerProfile` call the shared `resolveRequiredPersonalFreePlan(context)` helper (only when at least one personal tenant needs the `personal_free` plan).
  - The helper verifies the plan exists, `plan.isActive === true`, and `id`, `code`, and `nameAr` are valid non-empty strings.
  - If missing, inactive, or invalid: log `logger.error({ planCode: "personal_free", reason, operation, tenantId/tenantIds }, "Required active catalog plan personal_free is missing, inactive, or invalid")` and throw `new AppError("INTERNAL_ERROR", 500)`. The central error handler returns HTTP `500` with the safe `{ code: "INTERNAL_ERROR", message }` envelope. Never silently omit `personal_free`, never return an incomplete `200`, never fabricate an ID/record, and never modify/activate the catalog.
- **CR-4:** `GET /admin/v1/catalog/entitlement-keys` uses `requireStaffCan("customers.read")`; `POST /entitlement-keys` and `PUT /entitlements` stay `requireStaffCan("prices.manage")`.
- **CR-5:** Unit/route tests for every fix and confirmed decision + updated Postman examples in `docs/postman/Mail-Real all team.postman.json`.

### 3.2 Proposed Decisions Pending Review
None — all technical decisions (PD-1, PD-2 Option B, PD-3, PD-4, and Case B `trialing` alignment) have been investigated, resolved, and aligned with confirmed user requirements.

### 3.3 Unresolved Questions
**None.** All requirements, edge cases, schema invariants, and error contracts are resolved. Awaiting explicit Stage 1 approval and the exact feature branch name before beginning Stage 2.

---

## 4. Existing Functionality and Components to Reuse

- **`SubscriptionRepository.listForAdmin`** (`src/modules/billing/subscriptions/subscription.repository.ts`): Already selects and returns `billingInterval`.
- **`SubscriptionRepository.findEligibleByTenantIds`** (`src/modules/billing/subscriptions/subscription.repository.ts`): Already batched and used exclusively by `admin.repository.ts`; extend its `where` clause minimally to include `{ product: "personal", status: "trialing" }` (Case B).
- **`AuditRepository.findStaffNamesByIds`** (`src/modules/identity/audit/audit.repository.ts`): Already performs batched `staffUser.findMany` for `{ id, fullName }` — reuse and mirror with `findUserNamesByIds`.
- **`TenantRepository`** (`src/modules/identity/tenants/tenant.repository.ts`): Already imported in `overview.repository.ts` via `src/modules/identity/index.ts`; extend additively with `findCoreByIds` returning `TenantKind`.
- **`PlanRepository`** (`src/modules/catalog/plans/plan.repository.ts`): Already imported in `admin.repository.ts` via `src/modules/catalog/index.ts`; extend additively with `findActiveDisplayByCode`.
- **`logger`** (`src/core/logger/logger.ts`) and **`AppError`** (`src/core/errors/app-error.ts`): Reused for PD-3 and PD-4 anomaly logging and `500 INTERNAL_ERROR`.
- **`requireStaff` / `requireStaffCan`** (`src/core/auth/staff-auth.ts`) and **`STAFF_PERMISSIONS_MATRIX`** (`src/core/auth/permissions.ts`): Reused directly as-is for `customers.read` and `prices.manage`.
- **Existing test helpers & patterns:** `jest.spyOn` repository unit test style (`overview.repository.test.ts`, `admin.repository.test.ts`, `audit.service.test.ts`) and Supertest + `createApp` + `signStaffAccessToken` route test pattern (`infrastructure.routes.test.ts`).

---

## 5. Files / Modules to Create or Modify and Their Responsibilities

### Modified Source Files
1. **`src/modules/identity/tenants/tenant.repository.ts`**
   - Import `TenantKind` from `@prisma/client`.
   - Add `findCoreByIds(tenantIds: string[]): Promise<Array<{ id: string; name: string; kind: TenantKind }>>` (deduplicates IDs, returns `[]` immediately on empty input, single `db.tenant.findMany` query).
2. **`src/modules/billing/subscriptions/subscription.repository.ts`**
   - Update `findEligibleByTenantIds` (`lines 130-154`, used exclusively by `admin.repository.ts`) `where` clause to:
     `{ tenantId: { in: tenantIds }, OR: [{ status: { notIn: ["ended", "trialing"] } }, { product: "personal", status: "trialing" }] }`
     so `workspace`/`send` behavior stays unchanged while any `personal` `trialing` row is returned in the same single batched query (Case B alignment with `subscriptions.live_key` and `GET /api/v1/me`).
3. **`src/modules/platform/admin/overview.service.ts`**
   - Import `type { TenantKind } from "@prisma/client"`.
   - Update `AdminSubscriptionListItem` interface to add `tenant: { id: string; name: string; kind: TenantKind }` and `billingInterval: string` (preserving `tenantId: string` and all existing fields).
4. **`src/modules/platform/admin/overview.repository.ts`**
   - Import `type { TenantKind } from "@prisma/client"`, `AppError`, and `logger`.
   - Update `listSubscriptions` return type and implementation to fetch `tenantRepository.findCoreByIds(tenantIds)` in `Promise.all` alongside `planRepository.findManyByIds(planIds)` (single batched query per page, zero per-row queries).
   - For each subscription row: look up `tenantById.get(s.tenantId)`. If missing, log `logger.error({ subscriptionId: s.id, tenantId: s.tenantId }, "Subscription references missing tenant")` and throw `new AppError("INTERNAL_ERROR", 500)` (PD-3). Otherwise attach `tenant: { id: tenant.id, name: tenant.name, kind: tenant.kind }` and `billingInterval: s.billingInterval`.
5. **`src/modules/identity/audit/audit.repository.ts`**
   - Add `AdminAuditLogItem` (`AuditLogItem & { actorName: string | null }`) and `ListAdminAuditLogsResult` (`{ items: AdminAuditLogItem[]; nextCursor: string | null }`).
   - Add `findUserNamesByIds(userIds: string[]): Promise<Map<string, string>>` to `AuditRepository` interface and `PrismaAuditRepository` (deduplicated, short-circuits on empty array). Deduplicate `staffIds` in `findStaffNamesByIds`.
   - Export pure helper `toAdminAuditLogItem(r: AuditLogItem, staffNamesById: ReadonlyMap<string, string>, userNamesById: ReadonlyMap<string, string>): AdminAuditLogItem`, enforcing `r.actorType === "deleted_user"` FIRST (`actorName: null`, never resolving residual IDs, preserving `actorSnapshot` verbatim).
6. **`src/modules/catalog/plans/plan.repository.ts`**
   - Add `ActivePlanDisplay` (`{ id: string; code: string; nameAr: string; nameEn: string; isActive: boolean }`).
   - Add `findActiveDisplayByCode(code: string, client?): Promise<ActivePlanDisplay | null>` using `client.plan.findFirst({ where: { code, isActive: true }, select: { id: true, code: true, nameAr: true, nameEn: true, isActive: true } })` (explicitly enforcing `isActive: true` in the DB query, PD-4).
7. **`src/modules/platform/admin/admin.repository.ts`**
   - Import `AppError` and `logger`.
   - Define `PERSONAL_FREE_PLAN_CODE = "personal_free"` and `LIVE_PERSONAL_SUBSCRIPTION_STATUSES = new Set(["trialing", "active", "past_due", "restricted", "suspended"])` (Case B — aligned with `subscriptions.live_key`, `entitlement.repository.ts`, and `me.repository.ts`) plus `findLivePersonalSubscription(rows)`.
   - Add private helper `attachActorNames(page: ListAuditLogsResult): Promise<ListAdminAuditLogsResult>` (PD-1):
     - Excludes rows with `actorType === "deleted_user"` when collecting unique `actorStaffId`s and `actorUserId`s (never attempts lookups for `deleted_user` rows).
     - Conditionally invokes each repository method only when its ID array is non-empty, running both in parallel when both are needed and using an empty `Map` otherwise:
       ```ts
       const [staffNamesById, userNamesById] = await Promise.all([
         staffIds.length > 0
           ? auditRepository.findStaffNamesByIds(staffIds)
           : Promise.resolve(new Map<string, string>()),
         userIds.length > 0
           ? auditRepository.findUserNamesByIds(userIds)
           : Promise.resolve(new Map<string, string>()),
       ]);
       ```
     - Maps each row via `toAdminAuditLogItem`.
   - Add private helper `resolveRequiredPersonalFreePlan(context: { operation: "listCustomers" | "getCustomerProfile"; tenantId?: string; tenantIds?: string[] })` (PD-4):
     - Calls `planRepository.findActiveDisplayByCode(PERSONAL_FREE_PLAN_CODE)`.
     - Verifies the plan exists, `plan.isActive === true`, and `id.trim()`, `code.trim()`, and `nameAr.trim()` are all non-empty.
     - On any violation, logs structured `logger.error` (with `planCode`, `reason`, `operation`, and `tenantId`/`tenantIds`) and throws `new AppError("INTERNAL_ERROR", 500)`.
   - Update `listPlatformAudit` and `listTenantAudit` to return `Promise<ListAdminAuditLogsResult>` via `attachActorNames`.
   - Keep `dedupeByProduct` (`admin.repository.ts:73-82`) unchanged for all non-personal products (`workspace`, `send`), and handle `personal` safely around `dedupeByProduct`:
   - Update `listCustomers`:
     - Identify tenants needing `personal_free` (`tenant.kind === "personal"` and `!findLivePersonalSubscription(subsByTenant.get(tenant.id) ?? [])`).
     - When one or more tenants need `personal_free`, resolve `resolveRequiredPersonalFreePlan({ operation: "listCustomers", tenantIds: personalFreeTenantIds })` once per page (in `Promise.all` with `planRepository.findManyByIds(planIds)`). When none need it, 0 lookups run.
     - For `tenant.kind === "personal"`: keep non-personal products from `dedupeByProduct(tenantSubs)` unchanged; if `livePersonalSub` exists, include `livePersonalSub`'s plan (ensuring a `cancelled` row can never shadow a live row); otherwise omit any non-live (`cancelled`) personal row from the status-less `plans[]` summary and include `{ product: "personal", code: personalFreePlan.code, name: personalFreePlan.nameAr }`.
   - Update `getCustomerProfile`:
     - Run `dedupeByProduct(subscriptionRows)` on the persisted rows ONLY (never passing the synthetic `personal_free` entry into `dedupeByProduct`).
     - If `tenantInfo.kind === "personal"`:
       - If `livePersonalSub` exists: ensure `livePersonalSub` is the `personal` entry in the mapped list (never shadowed by a `cancelled` row), and do NOT synthesize `personal_free`.
       - If `!livePersonalSub`: `dedupeByProduct(subscriptionRows)` preserves the historical `cancelled` paid personal subscription with its original `planId` and `status: "cancelled"` intact; fetch `resolveRequiredPersonalFreePlan({ operation: "getCustomerProfile", tenantId })` in `Promise.all` with `planRepository.findManyByIds(planIds)`, and **after** `dedupeByProduct` prepend `{ product: "personal", plan: { id: personalFreePlan.id, code: personalFreePlan.code, name: personalFreePlan.nameAr }, status: "active" }` to `subscriptions[]` so both entries are present unchanged.
8. **`src/modules/platform/admin/admin.service.ts`**
   - Update return type annotations of `listPlatformAudit` and `listTenantAudit` from `ListAuditLogsResult` to `ListAdminAuditLogsResult`.
9. **`src/modules/catalog/entitlement-keys/entitlement-key.routes.ts`**
   - Change `GET /entitlement-keys` permission middleware from `requireStaffCan("prices.manage")` to `requireStaffCan("customers.read")`. Keep `POST /entitlement-keys` and `PUT /entitlements` on `requireStaffCan("prices.manage")`.

### Created / Modified Test Files
10. **`src/modules/platform/admin/overview.repository.test.ts`** (modified) — Add `listSubscriptions` unit tests for `tenant { id, name, kind }` (`business` & `personal`), `billingInterval`, single batched `tenantRepository.findCoreByIds` call with deduplicated IDs, empty page (0 batch calls), and PD-3 missing-tenant Data Integrity Anomaly (asserts `logger.error` with `{ subscriptionId, tenantId }` and `AppError("INTERNAL_ERROR", 500)`).
11. **`src/modules/platform/admin/admin.repository.test.ts`** (modified) — Add unit tests covering:
    - PD-1 `listPlatformAudit` and `listTenantAudit` `actorName` resolution (staff, user, api_key, system, `deleted_user` with null IDs, **`deleted_user` with residual `actorStaffId`**, **`deleted_user` with residual `actorUserId`**, missing lookup, empty page; **explicitly verifying zero repository method calls** (`expect(...).not.toHaveBeenCalled()`) on `findUserNamesByIds` for staff-only pages, on `findStaffNamesByIds` for user-only pages, and on both for `api_key`/`system`/`deleted_user`-only or empty pages, while both run in parallel when both actor types are present).
    - PD-2 Option B, PD-4, and Case B `listCustomers` & `getCustomerProfile`:
      - `personal_free` exists and is active (free personal tenant → shows `personal_free`; multiple free personal tenants on one page → 1 catalog lookup).
      - `personal_free` does not exist (`null`) → logs structured `logger.error`, throws `AppError("INTERNAL_ERROR", 500)`, never returns an incomplete `200` (tested in both `listCustomers` and `getCustomerProfile`).
      - `personal_free` exists but is inactive (`isActive: false`) → logs structured `logger.error`, throws `AppError("INTERNAL_ERROR", 500)`, never returns an incomplete `200` (tested in both `listCustomers` and `getCustomerProfile`).
      - Live paid Plus/Pro personal tenant (`active`, `past_due`, `restricted`, `suspended`, **and `trialing`** per Case B; including edge case where a `cancelled` personal row also exists with a newer `currentPeriodStart`) → shows paid live plan only, no `personal_free` added, skips `personal_free` lookup when none needed.
      - Historical `cancelled` Plus/Pro personal tenant (no live personal sub) → `listCustomers` shows `personal_free` in `plans[]`; **`getCustomerProfile` explicitly asserts the response `subscriptions[]` contains BOTH the synthetic `{ product: "personal", plan: { id: personalFreeId, code: "personal_free", name: "شخصي مجاني" }, status: "active" }` entry AND the original historical `{ product: "personal", plan: { id: plusOrProId, code: "personal_plus", name: "شخصي بلس" }, status: "cancelled" }` entry with its original plan and `cancelled` status completely unchanged (proving `dedupeByProduct` did not discard or replace it)**.
      - Business tenant (no sub or cancelled) → never receives `personal_free` and never triggers `personal_free` lookup; non-personal products (`workspace`, `send`) keep existing `dedupeByProduct` behavior unchanged.
12. **`src/modules/catalog/plans/plan.repository.test.ts`** (created, or added to existing plan tests) — Unit test verifying `PlanRepository.findActiveDisplayByCode` enforces `where: { code, isActive: true }` at the Prisma query level (returns active plan when present, returns `null` when missing or inactive).
13. **`src/modules/identity/audit/audit.service.test.ts`** (modified) — Update `fakeRepository` mock to satisfy `findUserNamesByIds`, add unit tests for `PrismaAuditRepository.findUserNamesByIds`, `findStaffNamesByIds` deduplication, and `toAdminAuditLogItem` (including `deleted_user` with residual `actorStaffId`/`actorUserId` returning `actorName: null` while preserving `actorSnapshot`), plus regression verification of `AuditService.list` (R21).
14. **`src/modules/catalog/entitlement-keys/entitlement-key.routes.test.ts`** (created) — Route-level Supertest tests verifying `GET /admin/v1/catalog/entitlement-keys`, `POST /admin/v1/catalog/entitlement-keys`, and `PUT /admin/v1/catalog/entitlements` across `super_admin`, `support`, `sales`, `finance`, `deliverability`, unauthenticated (`401`), and customer JWT (`403`).

### Documentation & Postman Deliverables (Stage 2 Only)
15. **`docs/postman/Mail-Real all team.postman.json`** (modified in Stage 2) — Add/update saved 200 response examples for the 6 affected admin endpoints (including free personal & PD-2 Option B cancelled-paid personal profile examples, plus `customers.read` note on `List Entitlement Keys`), validated as valid JSON.
16. **`AGENT/PR/admin-console-gaps.md`** (created in Stage 2) — Standardized 10-section PR description.
17. **`AGENT/features/admin-console-gaps/IMPLEMENTATION_REPORT.md`** (created in Stage 2) — Full implementation report with all mandatory history sections.
18. **`AGENT/features/admin-console-gaps/HANDOFF.md`** (updated in Stage 1 and Stage 2).
19. **`AGENT/project-context/API_ARCHITECTURE.md`** (updated in Stage 2 to reflect the admin endpoint response contracts and `GET /admin/v1/catalog/entitlement-keys` permission).

---

## 6. Integrations and Dependencies

- **Module boundaries (Zero Circular Dependencies):**
  - `platform/admin/overview.repository.ts` → `identity/index.ts` (`tenantRepository`), `billing/index.ts` (`subscriptionRepository`), `catalog/index.ts` (`planRepository`), `core/errors/app-error.ts`, `core/logger/logger.ts` — **zero new cross-module edges**.
  - `platform/admin/admin.repository.ts` → `identity/index.ts` (`auditRepository`, `toAdminAuditLogItem`, `AdminAuditLogItem`, `ListAdminAuditLogsResult`, `tenantRepository`, `userRepository`), `billing/index.ts`, `catalog/index.ts` (`planRepository`), `core/errors/app-error.ts`, `core/logger/logger.ts` — **zero new cross-module edges** (`audit/index.ts` already does `export * from "./audit.repository.js"`, re-exported by `identity/index.ts`).
  - `billing/subscriptions/subscription.repository.ts` → `@prisma/client`, `core/db/client.ts` — unchanged dependencies.
  - `catalog/entitlement-keys/entitlement-key.routes.ts` → `core/auth/staff-auth.ts` (`requireStaffCan`) — **already imported**.
- **Verification:** `npm run check:circular` must report `0` circular dependencies after implementation.
- **External integrations / queues / workers:** None affected.

---

## 7. Database and Prisma Schema Changes

**None.** No Prisma schema files, migrations, generated columns, CHECK constraints, indexes, or seed files need to be created or modified.
- `subscriptions.billing_interval`, `subscriptions.live_key`, `subscriptions_tenant_id_fkey` (`ON DELETE RESTRICT ON UPDATE RESTRICT`), `tenants.name`, `tenants.kind`, `staff_users.full_name`, `users.full_name`, `plans.code`, `plans.name_ar`, `plans.is_active`, and `entitlement_keys` already exist in the schema and migrations.
- Therefore, no `prisma migrate`, `prisma generate`, or `db:seed` operations are required.

---

## 8. API Endpoints and Validation Changes

No request schemas (params/query/body) or URL paths change. All response payload changes are additive (with PD-2 Option B, PD-3, PD-4, and Case B contracts documented below):

| Method | Full Mounted Path | Auth / Permission | Response / Behavior Change |
|---|---|---|---|
| `GET` | `/admin/v1/billing/subscriptions` | `requireStaff`, `requireStaffRole("super_admin", "finance")` | Each item in `data[]` adds `tenant: { id, name, kind: "business" \| "personal" }` and `billingInterval: "monthly" \| "yearly"`. `tenantId` and all other fields stay unchanged. Missing tenant reference logs `logger.error` and returns `500 INTERNAL_ERROR` (PD-3). |
| `GET` | `/admin/v1/audit` | `requireStaff`, `requireStaffCan("audit.read")` | Each item in `data[]` adds `actorName: string \| null` (`deleted_user` always `null` regardless of residual IDs, `actorSnapshot` unchanged; PD-1). |
| `GET` | `/admin/v1/customers/:tenantId/audit` | `requireStaff`, `requireStaffCan("audit.read")` | Each item in `data[]` adds `actorName: string \| null` (`deleted_user` always `null` regardless of residual IDs, `actorSnapshot` unchanged; PD-1). |
| `GET` | `/admin/v1/customers` | `requireStaff`, `requireStaffCan("customers.read")` | For `kind === "personal"` tenants with no live personal subscription (`trialing \| active \| past_due \| restricted \| suspended`), `plans[]` includes `{ product: "personal", code: "personal_free", name: "شخصي مجاني" }` as the current personal plan (even if a historical `cancelled` paid personal subscription exists). Missing/inactive `personal_free` catalog row logs `logger.error` and returns `500 INTERNAL_ERROR` (PD-4). |
| `GET` | `/admin/v1/customers/:tenantId` | `requireStaff`, `requireStaffCan("customers.read")` | For `kind === "personal"` tenants with no live personal subscription (`trialing \| active \| past_due \| restricted \| suspended`), `subscriptions[]` prepends `{ product: "personal", plan: { id, code: "personal_free", name: "شخصي مجاني" }, status: "active" }` as the current free plan while retaining any historical `cancelled` paid personal subscription untouched with `status: "cancelled"` (up to 2 `product: "personal"` entries; PD-2 Option B). Missing/inactive `personal_free` catalog row logs `logger.error` and returns `500 INTERNAL_ERROR` (PD-4). |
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

**`GET /admin/v1/audit` / `GET /admin/v1/customers/:tenantId/audit` item examples (PD-1):**
```json
[
  {
    "id": "101",
    "tenantId": "tenant-uuid",
    "actorUserId": null,
    "actorStaffId": "staff-uuid",
    "actorApiKeyId": null,
    "actorType": "staff",
    "actorName": "أحمد علي",
    "actorSnapshot": null,
    "action": "identity.tenant_status_changed",
    "targetType": "tenant",
    "targetId": "tenant-uuid"
  },
  {
    "id": "100",
    "tenantId": null,
    "actorUserId": null,
    "actorStaffId": null,
    "actorApiKeyId": null,
    "actorType": "deleted_user",
    "actorName": null,
    "actorSnapshot": {
      "deletedUserId": "user-uuid",
      "accountType": "viewer",
      "deletedAt": "2026-12-13T03:15:00.000Z"
    },
    "action": "meetings.recording_viewed",
    "targetType": "recording",
    "targetId": "rec-uuid"
  }
]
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
*(For a free personal account that never upgraded, `subscriptions` contains only the `personal_free` `active` entry; in `GET /admin/v1/customers`, both free and cancelled-paid personal accounts show `plans: [{ "product": "personal", "code": "personal_free", "name": "شخصي مجاني" }]`. For a live Plus/Pro personal account in `trialing | active | past_due | restricted | suspended`, both endpoints show only the paid plan.)*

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
- **Sensitive Data Hygiene & Deleted-User Privacy:**
  - Batch name lookups select **only** `{ id, fullName }` (never `email`, `phone`, `passwordHash`, `twofaSecretEnc`, or tokens) and skip `deleted_user` rows entirely so residual IDs are never resolved.
  - Tenant lookups select **only** `{ id, name, kind }`.
  - PD-3 / PD-4 error logs record strictly operational identifiers (`subscriptionId`, `tenantId`, `planCode`, `reason`, `operation`) — never PII or secrets.

---

## 10. Concurrency Risks, Invariants, Locking (`L1` → `L8`), Constraints, and Retry Strategy

- **Read-only operations only:** All four fixes modify strictly read-only `GET` endpoints (plus one read-only route authorization guard). No shared mutable rows are written, no transactions or `SELECT ... FOR UPDATE` row locks (`L1` → `L8`) are required, and no new race conditions are introduced.
- **Referential integrity invariant (PD-3):** `subscriptions_tenant_id_fkey` (`ON DELETE RESTRICT ON UPDATE RESTRICT`) and the single-transaction final purge (`wire-retention-deps.ts`) ensure every committed `subscriptions` row has a matching `tenants` row. If a cross-query purge race on a 5-year-old deleted tenant or DB corruption causes a missing tenant during page hydration, `OverviewRepository.listSubscriptions` fails closed with `logger.error` + `AppError("INTERNAL_ERROR", 500)`; a client retry succeeds cleanly once the atomic purge is visible to both queries.
- **Catalog configuration invariant (PD-4):** The `personal_free` catalog plan must exist and have `isActive === true` with non-empty `id`, `code`, and `nameAr`. Any violation fails closed with `logger.error` + `AppError("INTERNAL_ERROR", 500)` in both Customers List and Customer Profile.
- **Audit actor lookup consistency:** A staff/user row renamed concurrently during an audit read reflects its committed `fullName`; an unexpectedly missing ID returns `actorName: null` safely without crashing the audit view; `deleted_user` rows always return `actorName: null` without querying `staff_users` or `users`.

---

## 11. Error Handling, Logging, and Background-Job Behavior

- **Error handling:** Preserves existing `AppError` / central error handler behavior (`401`, `403`, `404`, `422`, `500`):
  - **PD-3 anomaly (`GET /admin/v1/billing/subscriptions`):** Missing tenant logs `logger.error({ subscriptionId, tenantId }, "Subscription references missing tenant")` and throws `new AppError("INTERNAL_ERROR", 500)`.
  - **PD-4 catalog misconfiguration (`GET /admin/v1/customers` & `GET /admin/v1/customers/:tenantId`):** Missing, inactive (`isActive !== true`), or invalid `personal_free` plan logs `logger.error({ planCode: "personal_free", reason, operation, ... }, "Required active catalog plan personal_free is missing, inactive, or invalid")` and throws `new AppError("INTERNAL_ERROR", 500)`.
  - Central error handler translates `AppError("INTERNAL_ERROR", 500)` into a safe localized HTTP `500` `{ code: "INTERNAL_ERROR", message }` response without leaking internal details.
- **Logging & Audit:** Preserves existing `staff.customer_profile_read` Redis-throttled audit logging on `GET /admin/v1/customers/:tenantId`. No sensitive fields logged.
- **Background jobs / events:** None affected.

---

## 12. Automated Testing Strategy

All permitted offline checks will run in Stage 2:
1. **Unit & route tests (Jest):**
   - `src/modules/platform/admin/overview.repository.test.ts`:
     - `listSubscriptions` returns `tenant: { id, name, kind }` (`business` & `personal`) and `billingInterval` (`monthly` & `yearly`), calls `tenantRepository.findCoreByIds` once per page with deduplicated tenant IDs, and skips tenant lookup on empty pages.
     - **PD-3 anomaly test:** when `tenantRepository.findCoreByIds` does not return a subscription's tenant, `listSubscriptions` logs via `logger.error` with `{ subscriptionId, tenantId }` and rejects with `AppError("INTERNAL_ERROR", 500)` (never returns `tenant: null`, never fabricates `kind: ""`).
   - `src/modules/platform/admin/admin.repository.test.ts`:
     - **PD-1 audit actorName tests** (`listPlatformAudit` and `listTenantAudit`):
       - `staff` row → staff `fullName`; `user` row → user `fullName`; `api_key` row → `null`; `system` row → `null`; missing ID in lookup map → `null`.
       - `deleted_user` with null actor IDs → `actorName: null`, `actorSnapshot` intact.
       - **`deleted_user` with residual `actorStaffId`** → `actorName: null`, `actorSnapshot` intact, `findStaffNamesByIds` NOT called.
       - **`deleted_user` with residual `actorUserId`** → `actorName: null`, `actorSnapshot` intact, `findUserNamesByIds` NOT called.
       - **Zero repository calls for absent actor types:** staff-only page asserts `expect(findUserNamesByIds).not.toHaveBeenCalled()`; user-only page asserts `expect(findStaffNamesByIds).not.toHaveBeenCalled()`; `api_key`/`system`/`deleted_user`-only or empty page asserts neither repository method is called; mixed staff+user page asserts 1 parallel call each.
     - **PD-2 Option B, PD-4 & Case B `listCustomers` tests:**
       - `personal_free` exists and is active: free personal tenant shows `personal_free` (`شخصي مجاني`); multiple free personal tenants on one page trigger only 1 `findActiveDisplayByCode("personal_free")` call.
       - Live paid Plus/Pro personal tenant (`active`, `past_due`, `restricted`, `suspended`, **and `trialing`** per Case B; including edge case with a newer `cancelled` personal row) → shows paid plan only, no `personal_free` added, skips `personal_free` lookup when none needed.
       - Historical `cancelled` Plus/Pro personal tenant (no live personal sub) → `plans` shows `personal_free` (`شخصي مجاني`) as the current plan (not the cancelled paid plan).
       - Business tenant (no sub or cancelled) → never receives `personal_free` and never calls `findActiveDisplayByCode`.
       - **PD-4 missing `personal_free` (`null`):** logs structured `logger.error`, throws `AppError("INTERNAL_ERROR", 500)`, never returns an incomplete `200`.
       - **PD-4 inactive `personal_free` (`isActive: false`):** logs structured `logger.error`, throws `AppError("INTERNAL_ERROR", 500)`, never returns an incomplete `200`.
     - **PD-2 Option B, PD-4 & Case B `getCustomerProfile` tests:**
       - `personal_free` exists and is active: free personal tenant → `subscriptions` contains `{ product: "personal", plan: { id, code: "personal_free", name: "شخصي مجاني" }, status: "active" }`.
       - Live paid Plus/Pro personal tenant (`active`, `past_due`, `restricted`, `suspended`, **and `trialing`** per Case B; including edge case with a newer `cancelled` personal row) → shows paid plan only, no `personal_free`.
       - **PD-2 Option B (`dedupeByProduct` preservation):** Historical `cancelled` Plus/Pro personal tenant (no live personal sub) → explicitly asserts `subscriptions` contains **both** `{ product: "personal", plan: { id: personalFreeId, code: "personal_free", name: "شخصي مجاني" }, status: "active" }` AND the original `{ product: "personal", plan: { id: plusOrProId, code: "personal_plus", name: "شخصي بلس" }, status: "cancelled" }` with its original plan and `cancelled` status unchanged (not discarded or replaced by `dedupeByProduct`).
       - Business tenant → never receives `personal_free`; non-personal products (`workspace`, `send`) keep existing `dedupeByProduct` behavior unchanged.
       - **PD-4 missing `personal_free` (`null`):** logs structured `logger.error`, throws `AppError("INTERNAL_ERROR", 500)`, never returns an incomplete `200`.
       - **PD-4 inactive `personal_free` (`isActive: false`):** logs structured `logger.error`, throws `AppError("INTERNAL_ERROR", 500)`, never returns an incomplete `200`.
   - `src/modules/catalog/plans/plan.repository.test.ts` (new):
     - Verifies `PlanRepository.findActiveDisplayByCode("personal_free")` queries Prisma with `where: { code: "personal_free", isActive: true }`, returning active plan data when matched and `null` when missing or inactive.
   - `src/modules/identity/audit/audit.service.test.ts`:
     - Unit tests for `PrismaAuditRepository.findUserNamesByIds`, `findStaffNamesByIds` deduplication, and `toAdminAuditLogItem` (explicitly verifying `deleted_user` with residual `actorStaffId` and residual `actorUserId` returns `actorName: null` even when maps contain those IDs, while preserving `actorSnapshot`), plus regression verification of existing `AuditService.list` (R21).
   - `src/modules/catalog/entitlement-keys/entitlement-key.routes.test.ts` (new):
     - Supertest route tests verifying `support` and `sales` get `200` on `GET /admin/v1/catalog/entitlement-keys` and `403` on `POST /admin/v1/catalog/entitlement-keys` and `PUT /admin/v1/catalog/entitlements`; `super_admin` gets `200`/`201`/`204`; `finance` and `deliverability` get `403` on all three; unauthenticated gets `401`; customer JWT gets `403`.
2. **Static & regression checks:**
   - `npm run check:circular` (must be `0` cycles)
   - `npm run typecheck`
   - `npx eslint` on all touched/created files
   - Targeted Jest regression across `src/modules/platform/admin`, `src/modules/identity/audit`, `src/modules/identity/tenants`, `src/modules/billing/subscriptions`, `src/modules/catalog/plans`, `src/modules/catalog/entitlement-keys`, `src/core/auth/permissions.test.ts`
   - JSON parse validation of `docs/postman/Mail-Real all team.postman.json`
3. **Not applicable / Not executed in Stage 2:**
   - No DB migrations or Prisma generation needed (Pre-PR Verification Gate: Not Applicable).
   - Live HTTP E2E against running DB (Stage 4) will not be run unless separately authorized.

---

## 13. Documentation Deliverables (Stage 2)

1. **`docs/postman/Mail-Real all team.postman.json`** — Update the 6 existing admin requests with accurate 200 example responses (including free personal, PD-2 Option B cancelled-paid personal profile, and PD-1 audit `actorName` / `deleted_user` examples, plus `customers.read` note on `List Entitlement Keys`), preserving all unrelated entries and validating JSON.
2. **`AGENT/PR/admin-console-gaps.md`** — 10-section PR description (no links to `IMPLEMENTATION_PLAN.md`), explicitly documenting PD-1 `deleted_user` precedence, PD-2 Option B, PD-3 Data Integrity Anomaly handling, PD-4 active `personal_free` catalog enforcement, and Case B `trialing` alignment.
3. **`AGENT/features/admin-console-gaps/IMPLEMENTATION_REPORT.md`** — Complete report including all 4 mandatory history sections.
4. **`AGENT/features/admin-console-gaps/HANDOFF.md`** — Updated after Stage 2 completion.
5. **`AGENT/project-context/API_ARCHITECTURE.md`** — Brief note on the updated `/admin/v1` responses and `GET /admin/v1/catalog/entitlement-keys` permission.

---

## 14. Implementation Order and Dependencies

*(Begins ONLY after explicit Stage 1 approval and creating the user-named feature branch from freshly fetched `origin/main`.)*

1. **Identity, Billing & Catalog repository helpers (no cross-module deps):**
   - Add `TenantRepository.findCoreByIds` (`kind: TenantKind`) in `src/modules/identity/tenants/tenant.repository.ts`.
   - Update `SubscriptionRepository.findEligibleByTenantIds` in `src/modules/billing/subscriptions/subscription.repository.ts` to include `{ product: "personal", status: "trialing" }` (Case B).
   - Add `AdminAuditLogItem`, `ListAdminAuditLogsResult`, `findUserNamesByIds`, deduplication in `findStaffNamesByIds`, and `toAdminAuditLogItem` (with `deleted_user` precedence) in `src/modules/identity/audit/audit.repository.ts`.
   - Add `PlanRepository.findActiveDisplayByCode` (`where: { code, isActive: true }`) in `src/modules/catalog/plans/plan.repository.ts`.
2. **Admin & Catalog route/service/repository wiring:**
   - Update `overview.service.ts` and `overview.repository.ts` (Gap 1: `tenant { id, name, kind: TenantKind }` + `billingInterval` + PD-3 Data Integrity Anomaly handling).
   - Update `admin.repository.ts` and `admin.service.ts` (Gap 2 + PD-1: `actorName` on both audit lists with `deleted_user` precedence; Gap 3 + PD-2 Option B + PD-4 + Case B: `LIVE_PERSONAL_SUBSCRIPTION_STATUSES` including `trialing`, `resolveRequiredPersonalFreePlan` strict active-plan check, `personal_free` in `listCustomers` and alongside retained `cancelled` paid rows in `getCustomerProfile`).
   - Update `entitlement-key.routes.ts` (Gap 4: `requireStaffCan("customers.read")` on `GET /entitlement-keys`).
3. **Tests:**
   - Update `overview.repository.test.ts`, `admin.repository.test.ts`, `audit.service.test.ts`.
   - Create `plan.repository.test.ts` and `entitlement-key.routes.test.ts`.
4. **Offline verification:**
   - Run targeted Jest suites, `npm run check:circular`, `npm run typecheck`, `npx eslint`.
5. **Documentation & Postman:**
   - Update `docs/postman/Mail-Real all team.postman.json` and validate JSON.
   - Write `AGENT/PR/admin-console-gaps.md`, `AGENT/features/admin-console-gaps/IMPLEMENTATION_REPORT.md`, update `AGENT/project-context/API_ARCHITECTURE.md`, and update `AGENT/features/admin-console-gaps/HANDOFF.md`.
6. **Hard stop before Stage 3** (no commit, no push).

# Task Handoff — Admin Console API Gaps

**Last Updated:** 2026-12-20 18:27 +02:00
**Current Status:** Awaiting Approval
**Current Workflow:** Stage 1
**Last Updated By:** Current task agent

## 1. Task Objective
- Close four admin console API gaps discovered on `main` (20 Dec):
  1. Add `tenant: { id, name, kind: TenantKind }` (batched per page; PD-3 Data Integrity Anomaly handling on missing tenant) and `billingInterval` to `GET /admin/v1/billing/subscriptions`.
  2. Add `actorName` (`staff_users.full_name` or `users.full_name`; `null` for `api_key`, `system`, and `deleted_user` with strict `actorType` precedence over any residual IDs, keeping `actorSnapshot` verbatim) to `GET /admin/v1/audit` and `GET /admin/v1/customers/:tenantId/audit` with parallel batched per-page lookups (PD-1).
  3. Show the active catalog plan `personal_free` (`isActive === true`, strict failure on missing/inactive per PD-4) for personal tenants without a live personal subscription (`trialing | active | past_due | restricted | suspended` per Case B alignment) in `GET /admin/v1/customers` (`plans`) and `GET /admin/v1/customers/:tenantId` (`subscriptions`, `product: "personal"`, `status: "active"`), while retaining any historical `cancelled` paid personal subscription untouched in the Profile (`status: "cancelled"`, PD-2 Option B).
  4. Allow `customers.read` on `GET /admin/v1/catalog/entitlement-keys` while keeping `POST /entitlement-keys` and `PUT /entitlements` on `prices.manage`.
- Relevant docs: `AGENT/features/admin-console-gaps/IMPLEMENTATION_PLAN.md`, BRD §5.2 / §14.1 / §16, Schema Lessons §7–§8, Designs 11.2 / 11.3 / 11.10 / 11.11.

## 2. Current State
- Stage 1 mandatory discovery, source inspection, BRD/Schema Lesson review, PD-1/PD-2/PD-3/PD-4 decision incorporation, and Case B `trialing` investigation are **complete**.
- Last completed step: Tightened `AGENT/features/admin-console-gaps/IMPLEMENTATION_PLAN.md` and `AGENT/features/admin-console-gaps/HANDOFF.md` with conditional actor repository lookups in `attachActorNames` and `dedupeByProduct` preservation analysis for PD-2 Option B.
- Current stage and approval boundary: **Stage 1 — Hard Stop awaiting explicit user Stage 1 approval and exact feature branch name**. No source code, tests, Postman files, Prisma schemas, or Git branches have been modified.

## 3. Completed Work
- Reviewed `AGENT/TASK_INSTRUCTIONS.md`, `AGENT/project-context/*`, BRD (`brd_extracted.txt`), Schema Lessons (`schema_lessons.txt`), `docs/followups/admin-customers-stage{1,-2,-3}.md`, Prisma schemas (`billing.prisma`, `identity.prisma`, `catalog.prisma`), `prisma/seed/catalog.seed.ts`, `me.repository.ts`, and `docs/postman/Mail-Real all team.postman.json`.
- Completed PD-1 `deleted_user` audit evidence review: verified `anonymizeTenantAuditLogsInTx` (`tenant-final-purge.repository.ts:116-152`) sets `actor_type = 'deleted_user'` while leaving `actor_staff_id` untouched, proving residual actor IDs can exist on `deleted_user` rows and `actorType === "deleted_user"` must take precedence in both batch ID filtering and `toAdminAuditLogItem`.
- Completed PD-3 schema/FK/lifecycle verification: verified `subscriptions_tenant_id_fkey` (`ON DELETE RESTRICT ON UPDATE RESTRICT`, never altered) and atomic single-transaction final purge (`wire-retention-deps.ts:316-455` → `billing/final-purge.repository.ts:94` before `tenant-final-purge.repository.ts:214`).
- Completed Item 4 (`trialing` for Personal subscriptions) verification: audited every `subscription.create`, `subscription.update`, `personal.repository.ts`, `billing.prisma:113`, `subscriptions.live_key`, `entitlement.repository.ts:44`, `me.repository.ts:66-72`, `kashier-webhook.jobs.ts:1910-1937`, and all callers of `findEligibleByTenantIds` (`admin.repository.ts` only) → concluded **Case B** (`trialing` cannot be ruled out at schema/legacy-data level; align live set to `trialing | active | past_due | restricted | suspended` and include `{ product: "personal", status: "trialing" }` in `findEligibleByTenantIds`).
- Inspected `dedupeByProduct` (`src/modules/platform/admin/admin.repository.ts:73-82`) and confirmed it keeps only the first row per `row.product` (dropping duplicates): documented that the synthetic `personal_free` entry MUST be prepended **after** `dedupeByProduct` (never passed into it) and that `findLivePersonalSubscription` prevents a `cancelled` row from shadowing a live personal row while keeping `dedupeByProduct` unchanged for `workspace`/`send`.
- Tightened `attachActorNames` to gate `auditRepository.findStaffNamesByIds` and `auditRepository.findUserNamesByIds` on `ids.length > 0` (resolving an empty `Map` when empty, parallel `Promise.all` when both are non-empty) so absent actor types trigger **zero repository method calls**.
- Updated `AGENT/features/admin-console-gaps/IMPLEMENTATION_PLAN.md` across all 14 sections with zero unresolved questions remaining.

## 4. Remaining Work
- Stage 2 implementation (pending explicit Stage 1 approval and user-provided feature branch name):
  - Create feature branch from freshly fetched `origin/main`.
  - Implement all 4 fixes across `identity`, `billing`, `catalog`, and `platform/admin`.
  - Add/update unit and route tests, run permitted offline checks (`check:circular`, `typecheck`, `eslint`, Jest).
  - Update Postman examples in `docs/postman/Mail-Real all team.postman.json` and validate JSON.
  - Write `AGENT/PR/admin-console-gaps.md`, `AGENT/features/admin-console-gaps/IMPLEMENTATION_REPORT.md`, update `AGENT/project-context/API_ARCHITECTURE.md`, and update `HANDOFF.md`.
- Stage 3 Git commit and push (pending separate explicit Stage 3 approval and exact commit message).
- Pre-PR Verification Gate: Not Applicable (no schema/migration/Prisma generation changes).
- Stage 4 HTTP E2E: Optional, not requested or authorized.

## 5. Decisions and Questions
- **Confirmed user decisions:**
  - **CR-1..CR-5:** Core requirements from task description.
  - **PD-1 (Confirmed 2026-12-20):** Conditional parallel batched lookups (`staffIds.length > 0 ? findStaffNamesByIds(staffIds) : Promise.resolve(new Map())` and `userIds.length > 0 ? findUserNamesByIds(userIds) : Promise.resolve(new Map())` in `Promise.all` — zero repository calls for absent actor types), customer-facing audit / `record()` / `findLastBlockedFromStatus()` unchanged, and **mandatory `deleted_user` rule**: `actorType === "deleted_user"` always yields `actorName: null` (no lookup attempted even with residual `actorStaffId`/`actorUserId`, `actorSnapshot` preserved verbatim).
  - **PD-2 Option B (Confirmed 2026-12-20):** Retain historical `cancelled` paid personal subscriptions unchanged with `status: "cancelled"` in Profile (`subscriptions[]`) by running `dedupeByProduct` strictly on DB rows first and prepending synthetic `active` `personal_free` **after** `dedupeByProduct` when no live personal subscription exists (up to 2 `product: "personal"` entries in Profile; live personal row always preferred over any `cancelled` row if both exist); show `personal_free` in Customers List (`plans[]`) whenever no live personal subscription exists.
  - **PD-3 (Confirmed 2026-12-20):** Strict `tenant: { id, name, kind: TenantKind }`. Missing tenant during subscription hydration is a Data Integrity Anomaly: log `logger.error({ subscriptionId, tenantId }, ...)` and throw `AppError("INTERNAL_ERROR", 500)`. Never return `tenant: null` or `kind: ""`.
  - **PD-4 (Confirmed 2026-12-20):** `PlanRepository.findActiveDisplayByCode(code)` enforces `where: { code, isActive: true }`. Both `listCustomers` and `getCustomerProfile` verify `personal_free` exists, `isActive === true`, and `id`/`code`/`nameAr` are valid non-empty strings; otherwise log structured `logger.error` and throw `AppError("INTERNAL_ERROR", 500)` (never silently omit, never return incomplete `200`, never fabricate or auto-activate).
  - **Case B `trialing` alignment (Verified & Resolved 2026-12-20):** `trialing` cannot be ruled out at schema/legacy-data level (`billing.prisma:113`, `subscriptions.live_key`, `entitlement.repository.ts:44`, `me.repository.ts:66-72`, `kashier-webhook.jobs.ts:1910`); live personal status set is `trialing | active | past_due | restricted | suspended`, and `findEligibleByTenantIds` includes `{ product: "personal", status: "trialing" }` without altering `workspace`/`send`.
- **Rejected proposals:**
  - Original PD-2 proposal (hiding `personal_free` when a `cancelled` personal row existed) — replaced by Option B.
  - Original PD-3 proposal (`kind: ""` fallback) — replaced by Data Integrity Anomaly (`500 INTERNAL_ERROR`).
  - Original PD-4 proposal (warn & silently omit `personal_free` when missing/inactive; `findUnique` without `isActive` check) — replaced by `findActiveDisplayByCode` (`isActive: true`) + strict `500 INTERNAL_ERROR` failure.
  - Original narrow `LIVE_PERSONAL_SUBSCRIPTION_STATUSES` omitting `trialing` — replaced by Case B alignment (`trialing | active | past_due | restricted | suspended`).
- **Pending questions:** **None.** Ready for explicit Stage 1 approval and exact feature branch name.

## 6. Approvals and Restrictions
- **Explicitly approved:** Stage 1 discovery, planning, and Stage 1 plan/handoff updates only.
- **Still requiring explicit approval:**
  - Explicit Stage 1 approval + exact feature branch name (to begin Stage 2).
  - Explicit Stage 3 approval + exact commit message (for commit/push).
  - Explicit Stage 4 approval (optional, if ever requested).
- **Forbidden without separate gate approval:** `prisma migrate`, `prisma generate`, `db:seed`, `db push`, DB resets/cleanup, `git commit`, `git push`, branch switching/creation prior to Stage 1 approval.

## 7. Git State
- **Current branch:** `feat/frontend-api-bugs-pq-readiness` (upstream `origin/feat/frontend-api-bugs-pq-readiness`)
- **HEAD commit:** `ac4feaa` (`merge: sync origin/main (PR #112) into feat/frontend-api-bugs-pq-readiness`)
- **Remote `origin/main`:** `5dfd13c` — must `git fetch origin main` before branching in Stage 2.
- **Working-tree status:** Only Stage 1 planning docs under `AGENT/features/admin-console-gaps/` (`IMPLEMENTATION_PLAN.md`, `HANDOFF.md`, ignored by `.gitignore`); zero tracked modifications.
- **Existing stashes:** 11 pre-existing stashes (`stash@{0}`..`stash@{10}`) — preserved untouched.
- **Commit/push status:** Not committed, not pushed.

## 8. Verification Results
- Commands executed (read-only discovery only): `git status`, `git log`, `git rev-parse`, PowerShell/Python read-only inspections of `prisma/schema/*`, `prisma/migrations/*/migration.sql`, `src/apps/wire-retention-deps.ts`, `src/modules/billing/*`, `src/modules/identity/*`, `src/modules/personal/*`, `src/modules/platform/admin/*`, `src/modules/catalog/*`, `brd_extracted.txt`, and `docs/postman/Mail-Real all team.postman.json`.
- No build, lint, typecheck, or test commands executed yet (Stage 1 only).

## 9. Blockers and Risks
- **Working-tree note for Stage 2 branching:** Current branch is `feat/frontend-api-bugs-pq-readiness` (`ac4feaa`); always `git fetch origin main` and create the user-named feature branch strictly from `origin/main`, never from `HEAD`.
- No technical blockers or unresolved questions remain.

## 10. Next Permitted Action
- Wait for the user's explicit **Stage 1 approval** of `AGENT/features/admin-console-gaps/IMPLEMENTATION_PLAN.md` and the **exact feature branch name**.
- Only after explicit approval: run `git fetch origin main`, create the exact user-named branch from `origin/main`, and proceed with Stage 2.

## 11. Evidence and References
- `AGENT/features/admin-console-gaps/IMPLEMENTATION_PLAN.md`
- PD-1 `deleted_user` evidence: `src/modules/identity/audit/audit.repository.ts:478-494` (`stampDeletedUserActorInTx`), `src/modules/identity/tenants/tenant-final-purge.repository.ts:116-152` (`anonymizeTenantAuditLogsInTx` leaves `actor_staff_id` untouched while setting `actor_type = 'deleted_user'`).
- PD-2 / `dedupeByProduct` / Case B `trialing` evidence: `src/modules/platform/admin/admin.repository.ts:73-82,195-298` (`dedupeByProduct` keeps first row per `row.product` only), `src/modules/identity/personal/personal.repository.ts:575-655,996-1036`, `src/modules/billing/kashier-webhooks/kashier-webhook.jobs.ts:1300-1311,1910-1937`, `prisma/seed/demo.seed.ts:100-112`, `prisma/schema/billing.prisma:113`, `prisma/migrations/20261021160000_billing_init/migration.sql:18-22` (`subscriptions.live_key`), `src/modules/billing/entitlements/entitlement.repository.ts:44`, `src/modules/identity/me/me.repository.ts:66-72`, `src/modules/billing/subscriptions/subscription.repository.ts:130-154`.
- PD-3 evidence: `prisma/schema/billing.prisma:105-128`, `prisma/schema/identity.prisma:1-4,92-95`, `prisma/migrations/20261021160000_billing_init/migration.sql:189` (`subscriptions_tenant_id_fkey ON DELETE RESTRICT ON UPDATE RESTRICT`), `src/apps/wire-retention-deps.ts:316-455`, `src/modules/billing/final-purge.repository.ts:68-95`, `src/modules/identity/tenants/tenant-final-purge.repository.ts:214`, `src/modules/identity/tenants/tenant.repository.ts:26-50`.
- PD-4 evidence: `src/modules/catalog/plans/plan.repository.ts:100-119`, `prisma/schema/catalog.prisma:45-63`, `prisma/seed/catalog.seed.ts:264`, `src/core/errors/error-codes.ts:8` (`INTERNAL_ERROR: 500`).

## 12. Handoff Notes
- Do not edit any application code, tests, or Postman files until the user explicitly approves Stage 1.
- Always branch from freshly fetched `origin/main`, never from `HEAD`.
- Enforce all four confirmed safeguards during Stage 2:
  1. PD-1: `actorType === "deleted_user"` always yields `actorName: null` without querying `staff_users`/`users`; gate each batch repository lookup in `attachActorNames` on `ids.length > 0` so absent actor types trigger zero repository calls.
  2. PD-2 Option B + Case B: `LIVE_PERSONAL_SUBSCRIPTION_STATUSES = Set(["trialing", "active", "past_due", "restricted", "suspended"])` + `findEligibleByTenantIds` returning `{ product: "personal", status: "trialing" }`; run `dedupeByProduct` strictly on DB rows first and prepend synthetic `active` `personal_free` **after** `dedupeByProduct` so historical `cancelled` paid rows are preserved unchanged in Profile alongside `personal_free`, while preferring any live personal row over a `cancelled` row if both coexist.
  3. PD-3: Strict `TenantKind`; missing tenant logs `logger.error` + throws `AppError("INTERNAL_ERROR", 500)`.
  4. PD-4: `findActiveDisplayByCode` (`isActive: true`) + strict validation of `id`/`code`/`nameAr`; missing/inactive/invalid logs `logger.error` + throws `AppError("INTERNAL_ERROR", 500)`.

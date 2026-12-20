# Task Handoff — Admin Console API Gaps

**Last Updated:** 2026-12-20 17:38 +02:00
**Current Status:** Awaiting Approval
**Current Workflow:** Stage 1
**Last Updated By:** Current task agent

## 1. Task Objective
- Close four admin console API gaps discovered on `main` (20 Dec):
  1. Add `tenant: { id, name, kind: TenantKind }` (batched per page; PD-3 anomaly handling on missing tenant) and `billingInterval` to `GET /admin/v1/billing/subscriptions`.
  2. Add `actorName` (`staff_users.full_name` or `users.full_name`; `null` for `api_key`, `system`, and `deleted_user`, keeping `actorSnapshot` unchanged) to `GET /admin/v1/audit` and `GET /admin/v1/customers/:tenantId/audit` with batched per-page lookups.
  3. Show the `personal_free` catalog plan for personal tenants without a live personal subscription (`active | past_due | restricted | suspended`) in `GET /admin/v1/customers` (`plans`) and `GET /admin/v1/customers/:tenantId` (`subscriptions`, `product: "personal"`, `status: "active"`), while retaining any historical `cancelled` paid personal subscription untouched in the Profile (`status: "cancelled"`, PD-2 Option B).
  4. Allow `customers.read` on `GET /admin/v1/catalog/entitlement-keys` while keeping `POST /entitlement-keys` and `PUT /entitlements` on `prices.manage`.
- Relevant docs: `AGENT/features/admin-console-gaps/IMPLEMENTATION_PLAN.md`, BRD §5.2 / §14.1 / §16, Schema Lessons §7–§8, Designs 11.2 / 11.3 / 11.10 / 11.11.

## 2. Current State
- Stage 1 mandatory discovery, source inspection, BRD/Schema Lesson review, PD-2 Option B plan update, and PD-3 FK/purge referential integrity investigation are **complete**.
- Last completed step: Updated `AGENT/features/admin-console-gaps/IMPLEMENTATION_PLAN.md` and `AGENT/features/admin-console-gaps/HANDOFF.md` with confirmed PD-2 Option B and verified PD-3 FK/purge findings & Data Integrity Anomaly handling.
- Current stage and approval boundary: **Stage 1 — Hard Stop awaiting explicit user approval of `IMPLEMENTATION_PLAN.md` (including PD-3 proposed handling) and the exact feature branch name**. No source code, tests, Postman files, Prisma schemas, or Git branches have been modified.

## 3. Completed Work
- Reviewed `AGENT/TASK_INSTRUCTIONS.md`, `AGENT/project-context/*`, BRD (`brd_extracted.txt`), Schema Lessons (`schema_lessons.txt`), `docs/followups/admin-customers-stage{1,-2,-3}.md`, Prisma schemas (`billing.prisma`, `identity.prisma`, `catalog.prisma`), `prisma/seed/catalog.seed.ts`, and `origin/main` `me.repository.ts` + `docs/postman/Mail-Real all team.postman.json`.
- Completed PD-3 schema/FK/lifecycle verification:
  - Verified `prisma/migrations/20261021160000_billing_init/migration.sql:189` enforces `subscriptions_tenant_id_fkey` (`FOREIGN KEY (tenant_id) REFERENCES tenants(id) ON DELETE RESTRICT ON UPDATE RESTRICT`), never dropped or altered by any subsequent migration.
  - Verified `subscriptions.tenant_id` (`NOT NULL`), `tenants.kind` (`TenantKind = business | personal`, `NOT NULL`), and `tenants.name` (`NOT NULL`).
  - Verified `runFinalDeletedAccountPurge` (`src/apps/wire-retention-deps.ts:316-455`) deletes `subscriptions` (`src/modules/billing/final-purge.repository.ts:94`) before `tenants` (`src/modules/identity/tenants/tenant-final-purge.repository.ts:214`) atomically in a single `db.$transaction`.
  - Concluded a missing tenant for a subscription is impossible in valid committed data → treat as Data Integrity Anomaly (`logger.error` + `AppError("INTERNAL_ERROR", 500)`), matching `tenant.repository.ts:26-50`.
- Updated `AGENT/features/admin-console-gaps/IMPLEMENTATION_PLAN.md` across §§1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14.

## 4. Remaining Work
- Stage 2 implementation (pending explicit Stage 1 approval and user-provided feature branch name):
  - Create feature branch from freshly fetched `origin/main`.
  - Implement all 4 fixes across `identity`, `catalog`, and `platform/admin` (incorporating PD-2 Option B and PD-3 anomaly handling).
  - Add/update unit and route tests, run permitted offline checks (`check:circular`, `typecheck`, `eslint`, Jest).
  - Update Postman examples in `docs/postman/Mail-Real all team.postman.json` and validate JSON.
  - Write `AGENT/PR/admin-console-gaps.md`, `AGENT/features/admin-console-gaps/IMPLEMENTATION_REPORT.md`, update `AGENT/project-context/API_ARCHITECTURE.md`, and update `HANDOFF.md`.
- Stage 3 Git commit and push (pending separate explicit Stage 3 approval and exact commit message).
- Pre-PR Verification Gate: Not Applicable (no schema/migration/Prisma generation changes).
- Stage 4 HTTP E2E: Optional, not requested or authorized.

## 5. Decisions and Questions
- **Confirmed user decisions:**
  - CR-1 through CR-5 directly from the task description.
  - **PD-2 Option B (Confirmed 2026-12-20):** Distinguish live personal subscriptions (`active | past_due | restricted | suspended`) from historical `cancelled` rows returned by `findEligibleByTenantIds`. Retain historical `cancelled` paid personal subscriptions unchanged with `status: "cancelled"` in `GET /admin/v1/customers/:tenantId` (`subscriptions[]`), AND include the synthetic `active` `personal_free` entry as the current free plan (so Profile may contain 2 `product: "personal"` entries). Show `personal_free` in `GET /admin/v1/customers` (`plans[]`) whenever there is no live personal subscription.
- **Rejected proposals:**
  - Original PD-2 proposal (hiding `personal_free` when a `cancelled` personal row existed) — replaced by user-confirmed Option B.
  - Original PD-3 proposal (manufacturing `{ id: s.tenantId, name: "", kind: "" }` on missing tenant) — rejected by user; replaced after FK/purge verification with Data Integrity Anomaly handling.
- **Proposed decisions awaiting confirmation in Stage 1 approval:**
  - PD-1: Enrich `actorName` in admin audit paths (`AdminAuditLogItem`) via parallel batched `findStaffNamesByIds` + `findUserNamesByIds`, leaving customer-facing `GET /api/v1/audit` and `auditRepository.record()` untouched.
  - **PD-3 (Revised):** Keep `tenant.kind` strictly typed as `TenantKind` (`business | personal`); if a subscription's tenant is missing from the batch lookup, log `logger.error({ subscriptionId, tenantId }, "Subscription references missing tenant")` and throw `AppError("INTERNAL_ERROR", 500)`.
  - PD-4: Use `plan.nameAr` (`"شخصي مجاني"`) for `personal_free`; if `personal_free` catalog row is absent, log `logger.warn` and skip synthesizing an empty-ID object.
- **Pending questions:** Confirm revised PD-3 handling, grant explicit Stage 1 approval, and provide exact feature branch name.

## 6. Approvals and Restrictions
- **Explicitly approved:** Stage 1 discovery, planning, and plan clarification updates only.
- **Still requiring explicit approval:**
  - Stage 1 plan approval (including revised PD-3) + exact feature branch name (to begin Stage 2).
  - Stage 3 approval + exact commit message (for commit/push).
  - Stage 4 approval (optional, if ever requested).
- **Forbidden without separate gate approval:** `prisma migrate`, `prisma generate`, `db:seed`, `db push`, DB resets/cleanup, `git commit`, `git push`, branch switching/creation prior to Stage 1 approval.

## 7. Git State
- **Current branch:** `feat/frontend-api-bugs-pq-readiness` (upstream `origin/feat/frontend-api-bugs-pq-readiness`)
- **HEAD commit:** `ac4feaa` (`merge: sync origin/main (PR #112) into feat/frontend-api-bugs-pq-readiness`)
- **Remote `origin/main`:** `5dfd13c` — must `git fetch origin main` before branching in Stage 2.
- **Working-tree status:** Only untracked Stage 1 planning docs under `AGENT/features/admin-console-gaps/` (`IMPLEMENTATION_PLAN.md`, `HANDOFF.md`, ignored by `.gitignore`); zero tracked modifications.
- **Existing stashes:** 11 pre-existing stashes (`stash@{0}`..`stash@{10}`) — preserved untouched.
- **Commit/push status:** Not committed, not pushed.

## 8. Verification Results
- Commands executed (read-only discovery only): `git status`, `git log`, `git diff --stat`, `git show`, PowerShell/Python read-only inspection of `brd_extracted.txt`, `origin/main:docs/postman/Mail-Real all team.postman.json`, `prisma/migrations/*/migration.sql`, `src/apps/wire-retention-deps.ts`, `src/modules/billing/final-purge.repository.ts`, and `src/modules/identity/tenants/tenant-final-purge.repository.ts`.
- No build, lint, typecheck, or test commands executed yet (Stage 1 only).

## 9. Blockers and Risks
- **Working-tree note for Stage 2 branching:** Current branch is `feat/frontend-api-bugs-pq-readiness` (`ac4feaa`); always `git fetch origin main` and create the user-named feature branch strictly from `origin/main`, never from `HEAD`.
- No technical blockers or security risks identified.

## 10. Next Permitted Action
- Wait for the user's explicit **Stage 1 approval** of `AGENT/features/admin-console-gaps/IMPLEMENTATION_PLAN.md` (including revised PD-3) and the **exact feature branch name**.
- Only after explicit approval: run `git fetch origin main`, create the exact user-named branch from `origin/main`, and proceed with Stage 2.

## 11. Evidence and References
- `AGENT/features/admin-console-gaps/IMPLEMENTATION_PLAN.md`
- PD-2 evidence: `src/modules/billing/subscriptions/subscription.repository.ts:130-154` (`findEligibleByTenantIds` uses `status: { notIn: ["ended", "trialing"] }`, which includes `cancelled`), `prisma/migrations/20261021160000_billing_init/migration.sql:18-22` (`live_key` generated column), `origin/main:src/modules/identity/me/me.repository.ts:71-77,113-121`.
- PD-3 evidence: `prisma/schema/billing.prisma:105-128`, `prisma/schema/identity.prisma:1-4,92-95`, `prisma/migrations/20261021160000_billing_init/migration.sql:189` (`subscriptions_tenant_id_fkey ON DELETE RESTRICT ON UPDATE RESTRICT`), `src/apps/wire-retention-deps.ts:316-455`, `src/modules/billing/final-purge.repository.ts:68-95`, `src/modules/identity/tenants/tenant-final-purge.repository.ts:214`, `src/modules/identity/tenants/tenant.repository.ts:26-50` (`logger.error` + `AppError("INTERNAL_ERROR", 500)` convention).

## 12. Handoff Notes
- Do not edit any application code, tests, or Postman files until the user explicitly approves Stage 1.
- Always branch from freshly fetched `origin/main`, never from `HEAD`.
- For PD-2 Option B, never treat any row returned by `findEligibleByTenantIds` as an active personal subscription; always check `LIVE_PERSONAL_SUBSCRIPTION_STATUSES` (`active | past_due | restricted | suspended`).
- For PD-3, never fabricate `kind: ""` or widen `tenant.kind` beyond `TenantKind`.

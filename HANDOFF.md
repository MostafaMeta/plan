# Task Handoff — Platform Content (Status Page, Announcements & Knowledge Base)

**Last Updated:** 2026-12-08 15:45+02:00
**Current Status:** Awaiting Approval (R1 Confirmation, Clean Monitoring Workspace Confirmation & Separate Stage 2 Authorization)
**Current Workflow:** Stage 1
**Last Updated By:** Current task agent

## 1. Task Objective
- Implement `src/modules/platform/content/` covering the public status page (`GET /api/v1/status` + independent resolved-incident history pagination `GET /api/v1/status/incidents`), signed-in active announcements (`GET /api/v1/announcements/active`), public knowledge base (`GET /api/v1/kb`, `GET /api/v1/kb/:slug`), staff admin management (`/admin/v1/content/*`) with split RBAC permissions and atomic `audit_log`, and Prisma schema + SQL migration for `status_incidents`, `announcements`, and `kb_articles`.
- **Explicit Scope Boundary:** Do **not** implement or calculate the 99.9% monthly availability SLA, uptime percentages, synthetic monitoring, downtime calculations, or SLA reports. Incident records alone do not prove 99.9% availability.
- References: `Mail_Real_BRD_v1.8` (§5.2, §15, §16 Content, §17, §20 Phase 5, §29, §32, §34, `FR-ADM-02`, `BR-21`, `BR-26`, `L-11`), `Mail_Real_Schema_Lessons`, `Schema_Guides/Schema_platform`, `Mail_Real_Backend_Architecture` (§4, §5, §15), `MailReal-Desktop-Complete.html` (`0.6`, `13.2`, `11.13`, `8.1`, `8.11`).

## 2. Current State
- **Stage:** Stage 1 — Plan Updated with Confirmed Decisions.
- **Last Completed Step:** Re-inspected authoritative BRD, Schema Lessons, Desktop UI mockup, `permissions.ts`, `permissions.test.ts`, `staff-auth.ts`, `api-key-auth.ts`, `connection.ts`, `audit.repository.ts`, recent `origin/main` migration SQL, and `api.ts`; verified all 12 Section-5 items; updated `IMPLEMENTATION_PLAN.md` and `HANDOFF.md` with confirmed Q1–Q6 and additional design decisions.
- **Approval Boundary:** Stage 1 planning decisions were approved **subject to updating plan/handoff**, and **NOT** authorizing Stage 2 yet. Zero application code, tests, schemas, migrations, dependencies, or Git state have been touched.

## 3. Completed Work
- Verified all 12 pre-implementation checks directly against source files (`IMPLEMENTATION_PLAN.md` §2.2).
- Updated `AGENT/features/platform-content/IMPLEMENTATION_PLAN.md` with Q1–Q6, split RBAC permissions, `body_ar`/`body_en`, parameterized `LIKE` `?q=`, `marked` + `sanitize-html`, independent past-incident pagination, incident-only post-commit status cache invalidation, `created_at`/`updated_at`, explicit 99.9% SLA scope boundary, and no incident reopen workflow.
- Identified and documented **R1** (exact `ar → en` fallback semantics under global `UNIQUE (slug)`).

## 4. Remaining Work
- Obtain user confirmation on **R1** (KB `ar → en` fallback behavior on detail & list routes under global `UNIQUE (slug)`).
- Wait for user confirmation that the `feat/monitoring-alerts-infrastructure` working tree is finished and clean.
- Wait for separate explicit Stage 2 authorization.
- Upon authorization: verify clean working tree, `git fetch origin main`, create `feat/platform-content` from verified `origin/main`, report branch/base commit/clean state, then execute Stage 2 implementation, offline checks, Postman update, PR doc, and implementation report.
- Later separately approved gates: Pre-PR Verification Gate (`prisma migrate deploy`, `prisma generate`, live MySQL/Redis integration tests) and Stage 3 (Git commit & push with exact user commit message).

## 5. Decisions and Questions
- **Confirmed User Decisions:**
  - **Q1 = Option A:** Global `UNIQUE (slug)` on `kb_articles` (distinct slugs for `ar`/`en`; no composite `(slug, locale)`).
  - **Q2 = Option B:** Separate `title_ar`, `title_en`, `body_ar`, `body_en` on `announcements` (all required non-empty; both title and body localized).
  - **Q3 = Option B:** Optional `?q=` search on `GET /api/v1/kb` via parameterized MySQL `LIKE` on `title` and `body` (no `FULLTEXT` / ngram index).
  - **Q4 = Split Staff Permissions:** `content.incidents.manage` (`super_admin` only), `content.announcements.manage` (`super_admin`, `support`), `content.kb.manage` (`super_admin`, `support`) using existing `STAFF_PERMISSIONS_MATRIX` + `requireStaffCan(...)`.
  - **Q5 = Option B:** `marked` + existing `sanitize-html`, returning both `body` (Markdown) and `bodyHtml` (sanitized HTML).
  - **Q6 = Branch Strategy:** Branch `feat/platform-content` from fetched `origin/main`, **no worktree**, **no branch creation until Monitoring working tree is confirmed clean**.
  - **Additional Confirmed Decisions:** `created_at` + `updated_at` on all 3 tables; admin paths `/admin/v1/content/*`; multiple open incidents per component allowed (`critical > major > minor`, else `working`); **Option C** independent cursor pagination for past incidents (`GET /api/v1/status/incidents`); incident-only post-commit status cache invalidation; injected `resolveAccountAudiences` at `api.ts` (single current tenant, `all` includes personal, `requireStatus("read-only")`, consistent `now`); KB publishing preserves state on edit; atomic `audit_log` (`actor_staff_id`, `tenant_id = null`, `before`, `after`); `SELECT ... FOR UPDATE` on existing-row mutations only; `rateLimitByIp` (`public-status`, `public-kb`); zero seeded content rows; 99.9% SLA explicitly out of scope; no incident reopen workflow.
- **Rejected Proposals:**
  - Single broad `content.manage` permission (replaced by 3 resource-specific permissions).
  - Single `announcements.body` column (replaced by `body_ar` + `body_en`).
  - `FULLTEXT ngram` index on `kb_articles` (replaced by parameterized `LIKE`).
  - Internal zero-dependency Markdown renderer (replaced by `marked` + `sanitize-html`).
  - Clearing status cache on announcements/KB mutations (restricted to status-relevant incident mutations only).
  - Separate Git worktree (forbidden; wait for clean Monitoring working tree).
- **Pending Questions:**
  - **R1:** Exact KB `ar → en` fallback semantics under global `UNIQUE (slug)`:
    - Detail route (`GET /api/v1/kb/:slug`): **R1-D1 (Recommended)** — `ar` request accepts an `en` row matching `:slug` as fallback, `en` request requires `en` (`404` for `ar`), noting distinct slugs (`foo-ar` vs `foo-en`) have no DB link; vs **R1-D2** — return published `:slug` regardless of `locale` header.
    - List route (`GET /api/v1/kb`): **R1-L1 (Recommended)** — strict `locale` filter (empty list if 0 `ar` rows); vs **R1-L2** — fall back to `en` when `ar` page 1 has 0 rows.

## 6. Approvals and Restrictions
- **Explicitly Approved Operations:** Updating `AGENT/features/platform-content/IMPLEMENTATION_PLAN.md` and `AGENT/features/platform-content/HANDOFF.md` only.
- **Explicitly Unauthorized Operations (Hard Stop):**
  - Modifying application code, tests, Prisma schemas, migrations, seeds, or Postman files.
  - Installing dependencies (`npm install marked`).
  - Creating/switching Git branches or creating a Git worktree.
  - Committing, pushing, merging, resetting, rebasing, stashing, or modifying the Monitoring working tree.
  - Running `prisma generate`, `prisma migrate`, `db:seed`, or any database operation.

## 7. Git State
- **Current Branch:** `feat/monitoring-alerts-infrastructure` (untouched)
- **HEAD Commit:** `ecf1b006cf63c862d49b11aeaa1e50c569156075`
- **`origin/main`:** `a6636aa344195a7d278325eb7a8d7f267a030428`
- **Working-Tree Status:** Dirty with pre-existing Monitoring work (completely untouched), plus the two Stage 1 docs under `AGENT/features/platform-content/` (`IMPLEMENTATION_PLAN.md`, `HANDOFF.md`).
- **Commit/Push Status:** Nothing committed, staged, stashed, or pushed.

## 8. Verification Results
- Read-only authoritative inspections completed for all 12 Section-5 verification items (files verified: `brd_extracted.txt`, `schema_lessons.txt`, `architecture.txt`, `MailReal-Desktop-Complete.html`, `permissions.ts`, `permissions.test.ts`, `staff-auth.ts`, `api-key-auth.ts`, `connection.ts`, `rate-limit.ts`, `audit.repository.ts`, `tenant.repository.ts`, `identity.public.ts`, `api.ts`, and `origin/main` migration SQL `20261206120000_support_tickets_and_ownership_transfers/migration.sql`).
- No build, lint, test, install, Prisma, or Git mutation commands executed.

## 9. Blockers and Risks
- **Workspace Blocker (Q6):** Must wait for user confirmation that `feat/monitoring-alerts-infrastructure` is finished and clean before creating `feat/platform-content` from fetched `origin/main`.
- **Remaining Spec Ambiguity (R1):** Exact `ar → en` fallback semantics on `GET /api/v1/kb/:slug` and `GET /api/v1/kb` under global `UNIQUE (slug)`.
- **Authorization Blocker:** Separate explicit Stage 2 authorization required before any implementation or `marked` installation.

## 10. Next Permitted Action
1. Wait for user confirmation on **R1** (KB `ar → en` fallback details under global `UNIQUE (slug)`).
2. Wait for user confirmation that the Monitoring workspace is finished and clean.
3. Wait for separate explicit authorization to begin Stage 2 (starting with `git fetch origin main` → `git checkout -b feat/platform-content origin/main` → verify & report branch/commit/clean status).
- **Requires explicit user approval:** Yes.

## 11. Evidence and References
- Plan: `AGENT/features/platform-content/IMPLEMENTATION_PLAN.md`
- Verified `origin/main` commit: `a6636aa344195a7d278325eb7a8d7f267a030428`
- Verified active Monitoring HEAD: `ecf1b006cf63c862d49b11aeaa1e50c569156075`

## 12. Handoff Notes
- `src/core/auth/permissions.ts` cleanly supports the 3 split permissions (`content.incidents.manage`, `content.announcements.manage`, `content.kb.manage`) via `STAFF_PERMISSIONS_MATRIX` without any auth-system changes; remember to check `allStaffActions` length in `src/core/auth/permissions.test.ts` on `origin/main` (23 actions before adding the 3 new ones = 26).
- On `origin/main`, `prisma/migrations/` ends at `20261209120200_drive_permissions_share_links`; pick a clean subsequent timestamp when creating the `platform_content` migration in Stage 2.
- `npm install marked` (Stage 2 only) will need sandbox/network handling per workspace rules; verify `marked` ships bundled TS declarations so no redundant `@types/marked` is added.

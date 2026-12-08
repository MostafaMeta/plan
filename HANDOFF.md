# Task Handoff — Platform Content (Status Page, Announcements & Knowledge Base)

**Last Updated:** 2026-12-08 12:15+02:00
**Current Status:** Awaiting Approval
**Current Workflow:** Stage 1
**Last Updated By:** Current task agent

## 1. Task Objective
- Implement `src/modules/platform/content/` covering the public status page (`GET /api/v1/status`), signed-in active announcements (`GET /api/v1/announcements/active`), public knowledge base (`GET /api/v1/kb`, `GET /api/v1/kb/:slug`), staff admin management (`/admin/v1/content/*`) with `audit_log` and status cache invalidation, and Prisma schema + SQL migration for `status_incidents`, `announcements`, and `kb_articles`.
- References: `Mail_Real_BRD_v1.8` (§15, §16 Content, §17, §20 Phase 5, §29, §32, §34, FR-ADM-02, BR-21, BR-26, L-11), `Mail_Real_Schema_Lessons`, `Schema_Guides/Schema_platform`, `Mail_Real_Backend_Architecture` (§4, §5, §15), `MailReal-Desktop-Complete.html` (screens `0.6`, `13.2`, `11.13`, `8.1`, `8.11`).

## 2. Current State
- **Stage:** Stage 1 (Discovery & Implementation Planning) — **Completed, awaiting explicit user approval**.
- **Last Completed Step:** Completed mandatory read-only review of BRD, Schema Lessons, Architecture, Desktop UI mockup, project-context docs, Git state (`HEAD` vs `origin/main`), Prisma schemas, and source code; saved `AGENT/features/platform-content/IMPLEMENTATION_PLAN.md`.
- **Approval Boundary:** Hard stop at Stage 1. No implementation code, Prisma schemas, migrations, tests, Postman files, or Git branches have been modified or created.

## 3. Completed Work
- Reviewed `AGENT/TASK_INSTRUCTIONS.md`, `AGENT/project-context/{README,ARCHITECTURE,MODULE_DEPENDENCIES,AUTHENTICATION_AND_SECURITY}.md`, `AGENT/foundation/{brd_extracted.txt,schema_lessons.txt,architecture.txt,MailReal-Desktop-Complete.html}`, `prisma/README.md`, `prisma/schema/{platform,identity}.prisma`, `src/apps/api.ts`, `src/core/auth/{require-auth,require-status,staff-auth,permissions,tokens}.ts`, `src/core/http/{rate-limit,pagination,locale,create-app}.ts`, `src/core/db/tenant-scope.ts`, `src/core/security/html-sanitizer.ts`, `src/modules/identity/{index,identity.public,tenants/tenant.repository,audit/audit.service,audit/audit.repository}.ts`, and `src/modules/platform/{index,support/*,settings/*,feature-flags/*,notifications/*,admin/*,alerts/*}`.
- Verified `origin/main` (`a6636aa`) vs active local branch `feat/monitoring-alerts-infrastructure` (`ecf1b00`, dirty working tree).
- Created `AGENT/features/platform-content/IMPLEMENTATION_PLAN.md` with all 14 required sections.

## 4. Remaining Work
- Obtain user decisions on Q1–Q6 and explicit Stage 1 approval (plus exact feature branch name).
- Pre-implementation Git workflow: safely preserve uncommitted work on `feat/monitoring-alerts-infrastructure` per user instruction, fetch `origin/main`, and create the approved feature branch.
- Stage 2: implement schema, migration, core updates, `src/modules/platform/content/*`, `api.ts` DI wiring, Jest tests, offline checks, Postman updates, PR description, and implementation report.
- Separate Pre-PR Verification Gate (if authorized later): `prisma migrate deploy`, `prisma generate`, live MySQL/Redis integration tests.
- Separate Stage 3 (after explicit approval + exact commit message): commit and push feature branch.

## 5. Decisions and Questions
- **Confirmed User Decisions:** None yet (awaiting user reply).
- **Rejected Proposals:** None.
- **Pending Questions (see `IMPLEMENTATION_PLAN.md` §3.2):**
  - **Q1:** `kb_articles` uniqueness — `UNIQUE (slug)` (Recommended) vs `UNIQUE (slug, locale)`.
  - **Q2:** `announcements` body — single `body` column (Recommended, exact Schema Lessons) vs `body_ar` + `body_en`.
  - **Q3:** Public KB search `?q=` — `FULLTEXT ngram` (Recommended) vs `LIKE` vs defer.
  - **Q4:** Admin RBAC permission `content.manage` — `super_admin` only (Recommended, BRD §5.2) vs `super_admin` + `support`.
  - **Q5:** Markdown rendering — zero-dependency internal renderer + existing `sanitize-html` (Recommended) vs adding `marked`.
  - **Q6:** Exact feature branch name + how to preserve existing uncommitted work on `feat/monitoring-alerts-infrastructure` before branching from `origin/main`.

## 6. Approvals and Restrictions
- **Explicitly Approved Operations:** Stage 1 planning only (`/start-task`).
- **Unauthorized Operations (Strictly Forbidden Until Explicit Approval):**
  - Any Stage 2 file edits (code, tests, Prisma schemas, migrations, seeds, Postman, docs).
  - Any Git branch creation, checkout, stash, commit, push, or merge.
  - Any `prisma migrate`, `prisma generate`, `db:seed`, `db push`, or live DB/Redis operations.
  - Stage 3 Git publish and Stage 4 HTTP E2E testing.

## 7. Git State
- **Current Branch:** `feat/monitoring-alerts-infrastructure`
- **HEAD Commit:** `ecf1b006cf63c862d49b11aeaa1e50c569156075` (`feat(send): implement usage metering and overage billing`)
- **`origin/main`:** `a6636aa344195a7d278325eb7a8d7f267a030428` (`Merge pull request #79 from metasoftware-2030/ci/docker-image`)
- **Working-Tree Status:** Dirty — contains pre-existing uncommitted tracked and untracked changes belonging to `feat/monitoring-alerts-infrastructure` (untouched by this task), plus two new Stage 1 untracked files:
  - `AGENT/features/platform-content/IMPLEMENTATION_PLAN.md`
  - `AGENT/features/platform-content/HANDOFF.md`
- **Commit/Push Status:** Nothing committed or pushed.

## 8. Verification Results
- Read-only repository and Git inspection commands executed and succeeded.
- No build, lint, test, Prisma, or database commands executed in Stage 1.

## 9. Blockers and Risks
- **Dirty Worktree Blocker (Q6):** Uncommitted changes on `feat/monitoring-alerts-infrastructure` must be preserved safely before creating the new feature branch from `origin/main` in Stage 2.
- **Open Spec Questions (Q1–Q5):** Require confirmation before implementation to avoid inventing business rules or schema deviations.

## 10. Next Permitted Action
- Wait for the user to answer Q1–Q6, provide the exact feature branch name, and give explicit Stage 1 approval.
- **Requires explicit user approval:** Yes (silence and Q&A answers alone are not approval).

## 11. Evidence and References
- Plan: `AGENT/features/platform-content/IMPLEMENTATION_PLAN.md`
- Git evidence: `git status --short --branch`, `git rev-parse HEAD`, `git rev-parse origin/main`, `git show origin/main:prisma/schema/platform.prisma`, `git show origin/main:src/apps/api.ts`.

## 12. Handoff Notes
- `src/modules/platform/content/` must remain strictly decoupled from `src/modules/identity/` (Architecture §5): inject `resolveAccountAudiences` and `recordAudit` at `src/apps/api.ts` rather than importing `identity` inside `platform/content/`.
- Remember that `origin/main` (`a6636aa`) does not contain `feat/monitoring-alerts-infrastructure` or `feat/send-usage-overage`; once branched from `origin/main`, inspect `prisma/migrations/` on that branch so the new migration timestamp sorts cleanly after `20261209120200_drive_permissions_share_links`.

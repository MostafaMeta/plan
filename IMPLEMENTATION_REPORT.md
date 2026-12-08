# Implementation Report — Platform Content (Status Page, Announcements & Knowledge Base)

**Feature Folder:** `AGENT/features/platform-content/`
**Branch:** `feat/platform-content` (created from fetched `origin/main` `c561377e84b5d2601e016e79d9efab8d43c04a24`)
**Workflow Stage:** Stage 2 — Completed (Offline Checks Passed; Stopped Before Git Commit/Push & DB Operations)
**Date:** 2026-12-08

---

## 1. Feature Overview
Implemented the Platform Content module (`src/modules/platform/content/`) providing:
- Public Platform Status Page (`GET /api/v1/status`) with Redis caching (`status:public:v1`, 60s TTL, graceful fallback) and independent cursor-paginated resolved incident history (`GET /api/v1/status/incidents`).
- Signed-in Customer Active Announcements (`GET /api/v1/announcements/active`) with single-tenant DI audience resolution (`all` + active `tenant_products`; personal tenants → `personal`) and bilingual `title` + `body` localization (`ar`/`en`).
- Public Knowledge Base (`GET /api/v1/kb`, `GET /api/v1/kb/:slug`) with published-only visibility, product visibility (`product` + `all`), parameterized `LIKE` `?q=` search (`ESCAPE '\\'`), `marked` + `sanitize-html` (`{ body, bodyHtml }`), Option D2 detail resolution, and Option L2 page-1 `ar → en` fallback with cursor-pinned locale and filter context.
- Staff Admin Content Management (`/admin/v1/content/{incidents,announcements,kb}`) with split permissions (`content.incidents.manage`, `content.announcements.manage`, `content.kb.manage`), `SELECT ... FOR UPDATE` row locks on existing-row mutations, atomic `audit_log` recording (`actor_staff_id`, `tenant_id = null`, `before`, `after`), and incident-only post-commit status cache invalidation.

## 2. Requirements Coverage
- **BRD §15, §16 Content, §17, §32, §34, FR-ADM-02, BR-21, BR-26, L-11:** Covered across public status, customer active announcements, public KB, and audited staff admin endpoints. 99.9% monthly availability SLA explicitly excluded as an approved scope boundary; 20 launch KB articles are content work (zero seeded rows).
- **Schema Lessons & `Schema_Guides/Schema_platform`:** Added `status_incidents`, `announcements` (`title_ar`, `title_en`, `body_ar`, `body_en` per Q2=B), and `kb_articles` (`UNIQUE (slug)` per Q1=A, `MEDIUMTEXT` body), with `created_at`/`updated_at` on all 3 tables.
- **Architecture §4, §5, §15:** `src/modules/platform/content/*` has zero imports from `src/modules/identity/*` and zero queries against identity tables; `resolveAccountAudiences` and `recordAudit` are injected at `src/apps/api.ts`. Cursor pagination (`{ items, nextCursor }`, limit `1..100`) and `Accept-Language` (`ar` default) enforced.

## 3. Files Created & Modified
- **Created:**
  - `prisma/migrations/20261213120000_platform_content/migration.sql` — Prepared MySQL 8.0.16+ DDL (`utf8mb4_0900_ai_ci`, `InnoDB`, enums, indexes, `UNIQUE`, `CHECK` constraints; no `FULLTEXT`).
  - `src/modules/platform/content/content.types.ts` — Domain enums/constants, record/DTO types, DI interfaces.
  - `src/modules/platform/content/markdown.ts` — `marked` (`18.4.1`) + `sanitize-html` strict KB allowlist sanitizer.
  - `src/modules/platform/content/status-cache.ts` — `RedisStatusCache` (`status:public:v1`, 60s TTL) with test/outage fallback.
  - `src/modules/platform/content/markdown.test.ts` — Unit tests for GFM rendering, Arabic RTL, and XSS defenses.
  - `src/modules/platform/content/content.routes.test.ts` — Supertest route, RBAC, rate-limit, D2/L2, and strict-validation tests.
  - `AGENT/PR/platform-content.md` — Standardized 10-section PR description.
  - `AGENT/features/platform-content/IMPLEMENTATION_REPORT.md` — This report.
- **Modified:**
  - `package.json`, `package-lock.json` — Installed `marked@^18.4.1` (bundled `./lib/marked.d.ts`).
  - `prisma/schema/platform.prisma` — Added `StatusComponent`, `IncidentSeverity`, `AnnouncementAudience`, `KbProduct`, `StatusIncident`, `Announcement`, `KbArticle`.
  - `prisma/README.md` — Added §31 documenting new tables, constraints, and raw-SQL access.
  - `src/core/db/tenant-scope.ts` — Added `"StatusIncident"` and `"Announcement"` to `PLATFORM_GLOBAL_MODELS`.
  - `src/core/auth/permissions.ts`, `src/core/auth/permissions.test.ts` — Added `content.incidents.manage`, `content.announcements.manage`, `content.kb.manage` with confirmed role mapping and tests.
  - `src/core/errors/{error-codes,messages.en,messages.ar}.ts` — Added 8 bilingual error codes/messages.
  - `src/modules/platform/content/content.{schemas,repository,service,controller,routes}.ts`, `content.service.test.ts` — Filled placeholder files.
  - `src/apps/api.ts` — Wired `platformContentService` DI (`resolveAccountAudiences`, `recordAudit`) and mounted public, customer, and admin routers.
  - `docs/postman/Mail-Real all team.postman.json` — Added folder `44 - Platform Content (Status, Announcements, KB)` (validated via `JSON.parse`).
  - `AGENT/project-context/{MODULE_DEPENDENCIES,API_ARCHITECTURE}.md` — Updated architecture docs.
  - `AGENT/features/platform-content/HANDOFF.md` — Updated 12-section handoff.

## 4. Architecture
Routes (`content.routes.ts`) → Middleware (`rateLimitByIp` / `requireAuth` + `requireStatus("read-only")` / `requireStaff` + `requireStaffCan(...)` → `validate`) → Controllers (`content.controller.ts`) → Service (`ContentService` in `content.service.ts`) → Parameterized SQL Repository (`PrismaContentRepository` in `content.repository.ts`) + `RedisStatusCache` (`status-cache.ts`) + `renderAndSanitizeMarkdown` (`markdown.ts`). Composition root `src/apps/api.ts` supplies `resolveAccountAudiences` and `recordAudit` from `src/modules/identity/index.ts`.

## 5. Database Changes (Prepared vs Executed)
- **Prepared in source files:** `prisma/schema/platform.prisma`, `prisma/migrations/20261213120000_platform_content/migration.sql`, `prisma/README.md` §31.
- **Executed against database:** **NONE** (strictly prohibited in Stage 2). `prisma migrate deploy`, `prisma generate`, and live DB integration tests require a separately approved Pre-PR Verification Gate.

## 6. Endpoints
All 19 endpoints (4 public, 1 customer, 14 staff admin) are documented in detail in `AGENT/PR/platform-content.md` §3 and added to `docs/postman/Mail-Real all team.postman.json` under folder `44 - Platform Content (Status, Announcements, KB)`.

## 7. Code Reuse
Reused `requireAuth`, `requireStatus`, `requireStaff`, `requireStaffCan`, `STAFF_PERMISSIONS_MATRIX`, `rateLimitByIp`, `validate`, `localeMiddleware`, `AppError`, `sanitize-html`, `redisConnection`, `db.$transaction`, `PLATFORM_GLOBAL_MODELS`, `Locale` Prisma enum, `getTenantKind`, `tenantRepository.findActiveProductCodes`, and `recordAudit`.

## 8. Security & Concurrency
- Public endpoints expose zero PII and enforce IP rate limiting (`public-status`, `public-kb`).
- KB HTML is rendered via `marked` and unconditionally sanitized via `sanitize-html` (stripping `<script>`, `<style>`, `<iframe>`, `on*`, `javascript:`/`vbscript:`/`data:`, non-`https` images; enforcing `rel="noopener noreferrer"`).
- Split staff permissions enforced via `STAFF_PERMISSIONS_MATRIX` + `requireStaffCan(...)`; customer tokens rejected `403` by `requireStaff`.
- Existing-row admin mutations lock the target row via `SELECT ... FOR UPDATE` inside `db.$transaction` before validation, update, and `recordAudit`; creates issue no row locks; `kb_articles_slug_uq` enforces global slug uniqueness (`P2002`/`1062` → `409 KB_SLUG_TAKEN`); status cache clears post-commit only on status-relevant incident mutations.

## 9. Testing Results

| Check / Command | Status | Exact Result |
|---|---|---|
| `npx prisma validate` | **PASSED** | `The schemas at prisma\schema are valid` |
| `npm run check:circular` | **PASSED** | `0` circular dependencies across `972` files |
| `npm run typecheck` | **PASSED** | `0` TypeScript errors |
| `npm run lint` | **PASSED** | `0` errors (`10` pre-existing warnings in unrelated `tools/staff-bootstrap.ts`) |
| `npm run build` | **PASSED** | `tsc && node tools/copy-assets.mjs` exited `0` |
| `npm test -- src/modules/platform/content/markdown.test.ts src/modules/platform/content/content.service.test.ts src/modules/platform/content/content.routes.test.ts src/core/auth/permissions.test.ts` | **PASSED** | `4/4` suites passed, `178/178` tests passed |
| Postman JSON validation (`JSON.parse`) | **PASSED** | Valid JSON (`45` top-level folders) |
| `prisma migrate deploy` | **NOT EXECUTED (Gated)** | Prohibited in Stage 2; requires Pre-PR Verification Gate |
| `prisma generate` | **NOT EXECUTED (Gated)** | Prohibited in Stage 2; requires Pre-PR Verification Gate |
| `npm run test:integration:real` (live MySQL + Redis) | **NOT EXECUTED (Gated)** | Prohibited in Stage 2; requires Pre-PR Verification Gate |
| Stage 4 HTTP E2E | **NOT EXECUTED (Gated)** | Requires separate Stage 4 approval |

**Unverified behavior:** Real MySQL `CHECK` constraint enforcement, live MySQL `UNIQUE (slug)` concurrent insert race, live `FOR UPDATE` locking, live `LIKE ... ESCAPE '\\'` execution, and live Redis cache `get`/`setex`/`del` have not been executed against real infrastructure (mocked unit/route tests only).

## 10. Pre-PR Verification Gate
Not yet requested or executed. Proposed gate commands (once user approves target non-production MySQL/Redis): `npx prisma migrate deploy`, `npx prisma generate`, and live MySQL/Redis integration tests for `platform-content`.

## 11. Unresolved Issues
None.

## 12. Final Status
Stage 2 implementation, offline verification, Postman collection update, PR description, and handoff are **complete**. Stopped before any Git commit/push or DB/Prisma execution.

---

## Mandatory History Sections

### H1. Questions & Answers
1. **Q1 (`kb_articles` slug uniqueness):** User confirmed **Option A** — global `UNIQUE (slug)` (distinct slugs for `ar`/`en`; no composite `(slug, locale)`).
2. **Q2 (`announcements` body localization):** User confirmed **Option B** — separate `title_ar`, `title_en`, `body_ar`, `body_en` columns (all required non-empty; both title and body localized).
3. **Q3 (Public KB `?q=` search):** User confirmed **Option B** — parameterized MySQL `LIKE` on `title` and `body`, no `FULLTEXT`/ngram index.
4. **Q4 (Staff RBAC permissions):** User confirmed **Split Permissions** — `content.incidents.manage` (`super_admin` only), `content.announcements.manage` (`super_admin`, `support`), `content.kb.manage` (`super_admin`, `support`).
5. **Q5 (Markdown renderer):** User confirmed **Option B** — `marked` + `sanitize-html`, returning both `body` and `bodyHtml`.
6. **Q6 (Branch & workspace isolation):** User confirmed `feat/platform-content` from fetched `origin/main` after Monitoring workspace cleanup (no worktree).
7. **R1-D (`GET /api/v1/kb/:slug` locale behavior):** User confirmed **Option D2** — return published, product-visible `:slug` regardless of requested locale; no cross-slug lookup or translation-group column.
8. **R1-L (`GET /api/v1/kb` list fallback & cursor pinning):** User confirmed **Option L2** — page-1 `ar → en` fallback with `{ resolvedLocale, fallbackApplied }`, cursor pinning `{ publishedAt, id, locale, fallbackApplied, filterHash }` across subsequent pages, `422` on tampered/mismatched cursor.
9. **Additional confirmed decisions:** `created_at`/`updated_at` on all 3 tables; `/admin/v1/content/*` paths; multiple open incidents allowed per component (`critical > major > minor`, else `working`); Option C independent past-incidents pagination (`GET /api/v1/status/incidents`); incident-only post-commit status cache invalidation; 99.9% SLA explicitly out of scope; no incident reopen workflow; zero seeded content rows.

### H2. Problems Encountered & Resolutions
1. **Sandbox network/lock restrictions during authorized `git fetch`, `git checkout -b`, and `npm install marked`:**
   - *Discovery:* Initial sandboxed `git ls-remote`, `git checkout -b` (`.git/index.lock` permission denied), and `npm install marked` (`ENOTFOUND registry.npmjs.org`) failed due to sandbox isolation.
   - *Resolution:* Executed only the isolated network/git-index commands (`git fetch origin main`, `git checkout -b feat/platform-content origin/main`, `npm install marked`) outside the sandbox per terminal sandbox rules; all subsequent builds, lint, typecheck, and Jest runs executed inside the sandbox.
2. **Initial Jest failures in `content.service.test.ts` (5 assertions):**
   - *Discovery:* First Jest run passed `markdown.test.ts`, `content.routes.test.ts`, and `permissions.test.ts`, while 5 assertions in `content.service.test.ts` failed.
   - *Root Cause:* (a) `AppError` exposes `.httpStatus` (not `.statusCode`/`.status`), and (b) CommonMark treats `<script>...</script>**هام**` on one line as a raw HTML block, requiring a blank line before `**هام**`.
   - *Resolution:* Updated the 5 assertions/test input in `src/modules/platform/content/content.service.test.ts`; re-ran Jest → `4/4` suites, `178/178` tests passed.

### H3. Decisions & Changes History
- **Plan v1 → v2 (User Stage 1 decisions):** Replaced single `content.manage` with 3 split permissions (Q4), single `announcements.body` with `body_ar`/`body_en` (Q2=B), `FULLTEXT ngram` with parameterized `LIKE` (Q3=B), internal Markdown renderer with `marked` + `sanitize-html` (Q5=B), global cache clear with incident-only post-commit invalidation, and added independent resolved-incident pagination (`GET /api/v1/status/incidents`) and explicit 99.9% SLA scope boundary.
- **Plan v2 → v3 (User R1 finalization):** Replaced initial R1-D1/R1-L1 recommendations with user-approved **Option D2** (detail returns published `:slug` regardless of requested locale) and **Option L2** (page-1 `ar → en` fallback with cursor-pinned locale & filter hash).
- **Stage 2 implementation:** Executed the finalized plan verbatim with zero unapproved deviations.

### H4. All Changes & Modifications History
1. **Git branch creation:** Created `feat/platform-content` from fetched `origin/main` (`c561377e84b5d2601e016e79d9efab8d43c04a24`) — verified via `git branch --show-current` and `git rev-parse`.
2. **Dependency (`package.json`, `package-lock.json`):** Installed `marked@18.4.1` (verified bundled `./lib/marked.d.ts`, no `@types/marked` added).
3. **Database schema & migration (Prepared, NOT applied):** Updated `prisma/schema/platform.prisma`, created `prisma/migrations/20261213120000_platform_content/migration.sql`, updated `prisma/README.md` §31 — verified with `npx prisma validate`.
4. **Core updates:** Updated `src/core/db/tenant-scope.ts`, `src/core/auth/permissions.ts`, `src/core/auth/permissions.test.ts`, and `src/core/errors/{error-codes,messages.en,messages.ar}.ts` — verified with `typecheck`, `lint`, and `permissions.test.ts`.
5. **Content module & composition root:** Implemented `src/modules/platform/content/{content.types,markdown,status-cache,content.schemas,content.repository,content.service,content.controller,content.routes}.ts` and wired DI + mounts in `src/apps/api.ts` — verified with `check:circular` (`0` cycles), `typecheck`, `lint`, `build`, and Jest (`178/178` passed).
6. **Tests:** Added `markdown.test.ts`, `content.routes.test.ts`, replaced `content.service.test.ts` placeholder, updated `permissions.test.ts` — verified with Jest (`4/4` suites, `178/178` tests passed).
7. **Documentation & Postman:** Updated `docs/postman/Mail-Real all team.postman.json` (JSON-validated), `AGENT/project-context/{MODULE_DEPENDENCIES,API_ARCHITECTURE}.md`, created `AGENT/PR/platform-content.md`, `AGENT/features/platform-content/IMPLEMENTATION_REPORT.md`, and updated `AGENT/features/platform-content/HANDOFF.md`.

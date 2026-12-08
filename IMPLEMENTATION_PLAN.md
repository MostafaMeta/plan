# Implementation Plan — Platform Content (Status Page, Announcements & Knowledge Base)

**Feature Folder:** `AGENT/features/platform-content/`
**Target Module:** `src/modules/platform/content/`
**Workflow Stage:** Stage 1 — Review, Plan & Approval to Implement
**Date:** 2026-12-08
**Status:** Awaiting Explicit Stage 1 Approval

---

## 1. Scope, Requirements & Acceptance Criteria

### 1.1 Business Scope
Implement the Platform Content feature (`src/modules/platform/content/`) covering three capabilities specified in `Mail_Real_BRD_v1.8` (§15, §16 Content, §17, §20 Phase 5, §29, §32, §34, `FR-ADM-02`, `BR-21`, `BR-26`, `L-11`), `Mail_Real_Schema_Lessons`, `Schema_Guides/Schema_platform`, `Mail_Real_Backend_Architecture` (§4, §5, §15), and `MailReal-Desktop.html` (screens `0.6`, `13.2`, `11.13`, `8.1`, `8.11`):

1. **Public Platform Status Page (`GET /api/v1/status`):**
   - Unauthenticated, public endpoint carrying zero customer/tenant PII.
   - Always returns all five platform components (`mail`, `web`, `meetings`, `api`, `billing`) with each component's current state (`working` when no open incident exists for that component; otherwise the worst open incident's severity: `critical` > `major` > `minor`), open incident titles/details, and past (resolved) incidents.
   - Cached server-side (Redis with safe fallback) and protected by the IP rate-limit helper (`rateLimitByIp`).
   - Cache is cleared whenever staff changes content (incidents, announcements, articles).

2. **In-App Dashboard Announcements (`GET /api/v1/announcements/active`):**
   - Signed-in customer endpoint (no token → `401`).
   - Returns active rows where `starts_at <= now` and (`ends_at IS NULL` or `ends_at > now`) and `audience` is either `all` or one of the caller's active account products (`tenant_products` where `deactivated_at IS NULL`; a tenant with `tenants.kind = 'personal'` maps to `personal`).
   - Localized title (`title_ar` or `title_en`) chosen from the request language (`Accept-Language` / `x-locale` / `?locale=`, defaulting to `ar`).
   - Strict Architecture §5 compliance: `src/modules/platform/content/` **never** imports `src/modules/identity/` and **never** queries `identity` tables directly; account products are resolved authoritatively at the composition root (`src/apps/api.ts`) and supplied with the request/DI boundary.

3. **Public Knowledge Base (`GET /api/v1/kb`, `GET /api/v1/kb/:slug`):**
   - Public endpoints (no sign-in required), protected by IP rate limiting (`rateLimitByIp`).
   - `GET /api/v1/kb?locale=&product=&limit=&cursor=` returns cursor-paginated (`{ items, nextCursor }`, limit `1..100`, default `20`) published articles (`published_at IS NOT NULL AND published_at <= now`) filtered by locale and matching `product` or `all`.
   - `GET /api/v1/kb/:slug` returns one published article, or `404` if not found or not yet published (`published_at IS NULL` or `published_at > now`).
   - Article body is stored as Markdown (`MEDIUMTEXT`) and sanitized before being rendered/shown as HTML (`sanitize-html`).

4. **Staff Admin Content Management (`/admin/v1/content/*`):**
   - Protected by the staff guard (`requireStaff` + `requireStaffCan(...)`) from Staff Accounts & Admin Login. A customer token is rejected with `403 FORBIDDEN`; no token returns `401 UNAUTHORIZED`.
   - **Incidents:** list, open (`title`, `component`, `severity`, `started_at`), edit, resolve (`resolved_at`).
   - **Announcements:** list, create, edit, end.
   - **KB Articles:** list, get, create, edit, publish (`published_at` set), unpublish (`published_at` cleared).
   - Every admin mutation writes an append-only `audit_log` row with `actor_staff_id`, `tenant_id = null`, `before`, and `after` inside the same database transaction (`FR-ADM-02`, `BR-21`), and clears the status cache post-commit.

### 1.2 Explicitly Out of Scope
- **Launch KB content (`§34`):** The 20 launch articles are content work, not code. Seeds add **no** articles, **no** incidents, and **no** announcements.
- **Automatic email templates (`§16 Content`):** Already implemented in `src/modules/platform/notifications/` (`GET/PUT /admin/v1/platform/notification-templates`). Not modified.
- **Scheduled maintenance page (`13.2`):** Static frontend maintenance screen linking to `/status`; no extra maintenance-mode toggle table is requested.

### 1.3 Acceptance Criteria
1. `GET /api/v1/status` without a token returns all five components (`mail`, `web`, `meetings`, `api`, `billing`); after staff opens a `critical` `mail` incident, `mail` reports `critical`; after staff resolves it, `mail` reports `working` again.
2. A Workspace user sees only announcements with `audience` in `['all', 'workspace']` and only within their active time window (`starts_at <= now` and `ends_at IS NULL OR ends_at > now`). No token returns `401`.
3. The public knowledge base (`GET /api/v1/kb` and `GET /api/v1/kb/:slug`) returns only published articles (`published_at IS NOT NULL AND published_at <= now`), filtered by requested language and product (including `all`); unpublished or missing slugs return `404`; duplicate slugs are refused (`409`).
4. Every admin content mutation writes one `audit_log` row with `actor_staff_id`, `before`, and `after`, clears the status cache, and refuses customer tokens (`403`).

---

## 2. Review Findings & BRD / Schema Lesson References

### 2.1 Repository & Git State Verification (Mandatory Context Recovery)
- **Active Git branch at review time:** `feat/monitoring-alerts-infrastructure` (`HEAD = ecf1b00`, with uncommitted tracked and untracked changes belonging to `monitoring-alerts-infrastructure`, including `prisma/migrations/20261212120000_team_alerts/`, `src/modules/platform/alerts/`, `src/core/monitoring/`, and modified `prisma/schema/platform.prisma`).
- **`origin/main` state (`a6636aa` — PR #79):**
  - `src/modules/platform/content/` contains 5 empty placeholder files (`content.controller.ts`, `content.repository.ts`, `content.routes.ts`, `content.schemas.ts`, `content.service.ts` — 0 bytes each) and `content.service.test.ts` (84 bytes, `test.todo`).
  - `prisma/schema/platform.prisma` ends at `CannedReply`; none of `status_incidents`, `announcements`, or `kb_articles` exist on `origin/main` or in the current working tree.
  - Latest migration on `origin/main`: `20261209120200_drive_permissions_share_links`.
  - `src/core/db/tenant-scope.ts` already includes `"KbArticle"` in `PLATFORM_GLOBAL_MODELS` (line 26), but does **not** yet include `"StatusIncident"` or `"Announcement"`.
  - **Pre-Stage-2 Git Blocker (see Q6):** Before creating the new feature branch from fetched `origin/main`, the user must confirm how to handle the existing uncommitted changes on `feat/monitoring-alerts-infrastructure` so no user work is discarded or mixed across branches.

### 2.2 BRD, Schema Lessons, Architecture & UI Findings
- **`Mail_Real_BRD_v1.8`:**
  - `§5.2` Staff roles: `super_admin` has full platform access; `support` handles customer lookup, tickets, and consented impersonation; `finance`, `deliverability`, `sales` have domain-scoped rights.
  - `§15` Customer support page: tickets, knowledge base, platform status.
  - `§16` Super Admin Content module: automatic email templates, in-app announcements, platform status page, knowledge base. Every action logged with actor.
  - `§17` Availability & Non-Functional: 99.9% monthly availability for mail & app, public status page, Arabic + English error/UI support (`ar` default), data in Egypt (`BR-26`).
  - `§29` Guaranteed availability per plan (`99.5%` / `99.9%` / `99.9% + credit`).
  - `§32` Public site includes platform status page (`0.6`).
  - `§34` Launch acceptance: KB covers top 20 questions before launch (content work).
  - `FR-ADM-02` / `BR-21`: Immutable audit log for every administrative action (who, what, when, before/after).
- **`Mail_Real_Schema_Lessons` (`AGENT/foundation/schema_lessons.txt`, lines 5193–5270):**
  - `kb_articles` (7 columns): `id` (uuid PK), `slug` (text UQ, required), `locale` (enum `ar`/`en`), `title` (text required), `body` (text required — `MediumText` per `Schema_Guides/Schema_platform`), `product` (enum `workspace`/`send`/`personal`/`all`), `published_at` (timestamptz optional).
  - `status_incidents` (6 columns): `id` (uuid PK), `title` (text required), `component` (enum `mail`/`web`/`meetings`/`api`/`billing`), `severity` (enum `minor`/`major`/`critical`), `started_at` (timestamptz required), `resolved_at` (timestamptz optional).
  - `announcements` (7 columns): `id` (uuid PK), `title_ar` (text required), `title_en` (text required), `body` (text required), `audience` (enum `all`/`workspace`/`send`/`personal`), `starts_at` (timestamptz required), `ends_at` (timestamptz optional).
- **`Mail_Real_Backend_Architecture` (`AGENT/foundation/architecture.txt`, §§4, 5, 15):**
  - §4: `platform` owns `content/` (`status_incidents`, `announcements`, `kb_articles`).
  - §5: Module boundaries — calls only go downward; `platform` is the lowest layer and **never** imports `identity` or queries `identity` tables; zero circular dependencies (`npm run check:circular`).
  - §15: Cursor pagination `?limit=20&cursor=... -> { items, nextCursor }` (limit max 100), `Accept-Language` (`ar` default, `en` supported), unified error envelope `{ code, message, details }`.
- **`MailReal-Desktop-Complete.html`:**
  - `0.6 حالة المنصة`: displays active incident banner (if any) and all 5 components (`البريد`, `بريد الويب`, `الاجتماعات`, `Send API`, `الدفع عبر Kashier`) with current status.
  - `11.13 المحتوى`: Admin Content screen with sections for Email Templates (already implemented), Announcements (title, audience, time window, active badge, create), Platform Status (component statuses, active incidents, add incident), and KB articles.
  - `8.1` & `8.11`: Customer dashboard home (announcements banner) and Support page (tickets + KB articles list + status link).

### 2.3 Codebase Observations
- `sanitize-html` (`2.17.1`) and `@types/sanitize-html` (`2.16.0`) are already installed in `package.json`, and `src/core/security/html-sanitizer.ts` provides a mail-signature sanitizer. No Markdown parser library (`marked`, etc.) is currently in `package.json`.
- `src/core/http/locale.ts` (`localeMiddleware`) already sets `req.locale` (`"ar" | "en"`) from `?locale=`, `x-locale`/`locale`, and `Accept-Language` (default `"ar"`).
- `src/core/http/rate-limit.ts` (`rateLimitByIp`) supports dedicated Redis prefixes (`storePrefix`) and falls back to an in-memory store in `NODE_ENV === "test"`.
- `src/core/auth/staff-auth.ts` (`requireStaff`, `requireStaffCan`) rejects missing tokens with `401 UNAUTHORIZED`, valid customer tokens with `403 FORBIDDEN`, disabled staff with `403 FORBIDDEN`, and missing permissions with `403 FORBIDDEN`.
- `src/modules/identity/index.ts` already exports `tenantRepository` (`findActiveProductCodes`), `getTenantKind`, and `recordAudit` — all reusable at `src/apps/api.ts` for DI into `platform/content/` without `platform` ever importing `identity`!
- Existing platform modules (`team_alerts`, `send_ip_pools`, `send_usage_overage`) use parameterized `Prisma.sql` (`$queryRaw` / `$executeRaw`) for newly introduced tables so Stage 2 offline `typecheck`, `lint`, `build`, and unit tests pass cleanly without running `prisma generate` (which is forbidden before the Pre-PR Verification Gate).

---

## 3. Confirmed Requirements, Proposed Decisions & Unresolved Questions

### 3.1 Confirmed Requirements (Fixed by Task Prompt, BRD & Schema Lessons)
1. Three new tables in `prisma/schema/platform.prisma` + SQL migration: `status_incidents`, `announcements`, `kb_articles`.
2. Exact enums: `component` (`mail`, `web`, `meetings`, `api`, `billing`), `severity` (`minor`, `major`, `critical`), `audience` (`all`, `workspace`, `send`, `personal`), `locale` (reuse existing `Locale`: `ar`, `en`), `product` (`workspace`, `send`, `personal`, `all`).
3. `kb_articles.body` is `@db.MediumText` containing Markdown, sanitized before HTML display.
4. `GET /api/v1/status`: public (no sign-in), IP rate-limited, cached, no customer data, returns all 5 components (`working` when no open incident; else open incident severity), open incident titles, and past incidents.
5. `GET /api/v1/announcements/active`: requires customer auth (`401` if unauthenticated), filters `starts_at <= now` and `(ends_at IS NULL OR ends_at > now)`, matches `audience = 'all'` or caller's active `tenant_products` (`tenants.kind = 'personal'` → `personal`), title localized via request language (`title_ar` / `title_en`), `platform` never imports `identity` or queries `identity` tables.
6. `GET /api/v1/kb?locale=&product=&limit=&cursor=` (public, cursor-paginated, published only `published_at IS NOT NULL AND published_at <= now`, matching requested product or `all`) and `GET /api/v1/kb/:slug` (public, published only, `404` if missing or unpublished).
7. Admin CRUD/lifecycle endpoints behind `requireStaff` + staff permission guard:
   - Incidents: list, open, edit, resolve.
   - Announcements: list, create, edit, end.
   - KB Articles: list, create, edit, publish, unpublish.
   - Every admin mutation writes an `audit_log` row (`actor_staff_id`, `before`, `after`, `tenant_id = null`) and clears the status cache.
8. Seed adds **no** articles, **no** incidents, and **no** announcements.

### 3.2 Unresolved Questions Requiring User Confirmation

| ID | Topic | What Is Unclear / Conflicting | Options | Recommendation |
|---|---|---|---|---|
| **Q1** | `kb_articles` slug uniqueness | `Schema_Guides/Schema_platform` notes `UQ (slug, locale)` as an open question, whereas `Schema_Lessons` and the task Requirements specify `slug UNIQUE` ("a duplicate slug is refused") and `GET /api/v1/kb/:slug` without locale in the path. | **A:** `UNIQUE (slug)` globally (Arabic & English articles have distinct slugs, e.g. `connect-domain-ar`, `connect-domain-en`).<br>**B:** `UNIQUE (slug, locale)`, allowing the same slug once per locale and having `GET /api/v1/kb/:slug` resolve by `?locale=` / `Accept-Language` (default `ar`). | **Option A** — strictly matches Requirements ("slug UNIQUE", "duplicate slug is refused") and `GET /api/v1/kb/:slug`. |
| **Q2** | `announcements` body column (`body` vs `body_ar`/`body_en`) | `Schema_Guides/Schema_platform` lists `body_ar / body_en` as an open question, whereas `Schema_Lessons` and Requirements specify `title_ar`, `title_en`, and a single `body` column ("The title follows the request language"). | **A:** Keep exact Schema Lessons columns (`title_ar`, `title_en`, `body`).<br>**B:** Replace `body` with `body_ar` + `body_en` and return localized `body` alongside localized `title`. | **Option A** — matches Schema Lessons and Requirements verbatim. |
| **Q3** | Public KB search (`?q=`) & indexing | `Schema_Guides/Schema_platform` lists `FULLTEXT ngram vs LIKE` as an open question; Requirements only list `GET /api/v1/kb?locale=&product=&limit=&cursor=`. | **A:** Add optional `?q=` search with a hand-written MySQL `FULLTEXT KEY kb_articles_search_ft (title, body) WITH PARSER ngram` (matching `drive_files_name_ft` in `prisma/README.md` §25, supporting Arabic & English; `LIKE` fallback for 1-char queries).<br>**B:** Add optional `?q=` using parameterized `LIKE` on `title` / `body` (no `FULLTEXT` index).<br>**C:** Do not implement `?q=` search in this task. | **Option A** (or **Option C** if strictly deferring search). Recommend **Option A** for Arabic/English KB usability without breaking the `?locale=&product=&limit=&cursor=` contract. |
| **Q4** | Staff role permission matrix for `/admin/v1/content/*` | `STAFF_PERMISSIONS_MATRIX` (`src/core/auth/permissions.ts`) has no `content.manage` action yet. BRD §5.2 assigns platform-wide management to `super_admin` (and `notificationTemplateAdminRoutes` uses `super_admin`-only `platform_settings.manage`), while `support` is listed for customers/tickets/impersonation. | **A:** Add `content.manage` to `StaffPermissionAction` and grant it to `super_admin` only.<br>**B:** Add `content.manage` and grant it to `super_admin` and `support`. | **Option A** — aligns strictly with BRD §5.2 and existing `notificationTemplateAdminRoutes`. |
| **Q5** | Markdown-to-HTML rendering dependency | `sanitize-html` (`2.17.1`) is already installed, but no Markdown parser package is in `package.json`. | **A:** Build a compact, well-tested internal Markdown-to-HTML converter (`src/modules/platform/content/markdown.ts`) and always pass its output through `sanitize-html` with a KB allowlist (zero new dependencies). Return both `body` (Markdown) and `bodyHtml` (sanitized HTML) on `GET /api/v1/kb/:slug`.<br>**B:** Add `marked` to `package.json` and pipe `marked.parse(body)` through `sanitize-html`. | **Option A** — zero new npm dependencies, offline-safe, deterministic, and strictly sanitized by `sanitize-html`. |
| **Q6** | Feature branch name & dirty worktree on `feat/monitoring-alerts-infrastructure` | Current workspace has uncommitted tracked/untracked changes on `feat/monitoring-alerts-infrastructure`, while Stage 2 requires branching from fetched `origin/main` (`a6636aa`). | Provide: (1) the exact feature branch name for this task, and (2) whether to commit/save `feat/monitoring-alerts-infrastructure` first or use a separate `git worktree` from `origin/main`. | Confirm branch name and preferred way to preserve existing worktree changes before Stage 2 starts. |

### 3.3 Proposed Technical Decisions (Default Implementation Choices Unless Overridden)
1. **Audit timestamps (`created_at`, `updated_at`):** Add `created_at DATETIME(3) DEFAULT CURRENT_TIMESTAMP(3)` and `updated_at DATETIME(3)` to all 3 tables (matching `support_tickets`, `canned_replies`, `platform_settings`) so admin cursor pagination for unpublished KB drafts (`published_at IS NULL`) is deterministic. *(If you prefer zero extra columns beyond Schema Lessons' 6/7/7 columns, confirm and we will omit them and use `id` tie-breaking.)*
2. **Admin route prefix:** Mount admin routes under `/admin/v1/content/` (`/incidents`, `/announcements`, `/kb`) to mirror Screen `11.13 المحتوى` and `src/modules/platform/content/`.
3. **Open incident timing & multiple open incidents:**
   - Open incidents counted for current component status: `resolved_at IS NULL AND started_at <= now` (a future-scheduled incident does not prematurely mark a component degraded before `started_at`).
   - If a component has multiple simultaneous open incidents, its status is the highest severity (`critical > major > minor`), and all open incident titles for that component are returned.
   - `pastIncidents` on `GET /api/v1/status` returns the 20 most recent resolved incidents (`resolved_at IS NOT NULL`, `ORDER BY started_at DESC, id DESC`) so the cached payload remains bounded.
4. **Status caching:** Redis key `status:public:v1` with `60s` TTL (`redisConnection.get` / `set(..., "EX", 60)` / `del`), with an in-memory TTL fallback when `NODE_ENV === "test"` or if Redis throws a transient error. Every admin content mutation clears BOTH caches **post-commit**.
5. **Announcements auth & status level:** `GET /api/v1/announcements/active` uses `requireAuth` + `requireStatus("read-only")` (matching `GET /api/v1/support/tickets`), so `trial`, `active`, `past_due`, and `restricted` users see dashboard announcements while `suspended`/`cancelled`/`deleted`/`blocked` are refused per BRD §25. Signed-in viewer accounts (`tenantId` absent) match `audience = 'all'` only.
6. **Account products DI (Architecture §5):** Never trust client-supplied products. `createCustomerContentRoutes({ resolveAccountAudiences })` is wired in `src/apps/api.ts` using `identity`'s exported `tenantRepository.findActiveProductCodes(tenantId)` and `getTenantKind(tenantId)`. Similarly, `createAdminContentRoutes({ recordAudit })` receives `recordAudit` from `src/modules/identity/index.ts` at `src/apps/api.ts`. Consequently, `src/modules/platform/content/` has **zero** imports from `src/modules/identity/` and **zero** queries against `identity` tables.
7. **KB list vs detail payload:** `GET /api/v1/kb` returns lightweight summaries (`id`, `slug`, `locale`, `title`, `product`, `publishedAt`) without full `bodyHtml`; `GET /api/v1/kb/:slug` returns the full article including `body` (Markdown) and `bodyHtml` (sanitized HTML). When `?product=` is omitted on `GET /api/v1/kb`, all products for the resolved locale are returned; when `?product=workspace|send|personal` is passed, `product IN (requested, 'all')` is returned; when `?product=all` is passed, `product = 'all'` is returned.
8. **Ending an announcement early:** `POST /admin/v1/content/announcements/:id/end` sets `ends_at = now` if `now >= starts_at`, or `ends_at = starts_at` if `starts_at > now` (making the half-open window `[starts_at, ends_at)` empty while satisfying `CHECK (ends_at IS NULL OR ends_at >= starts_at)`). If already ended (`ends_at !== null && ends_at <= now`), returns `409 ANNOUNCEMENT_ALREADY_ENDED`.
9. **Parameterized raw SQL repository:** Follow the established Stage 2 pattern (`team-alert.repository.ts`, `send-ip-pools`, `send-usage-overage`) by accessing `status_incidents`, `announcements`, and `kb_articles` via parameterized `Prisma.sql` (`$queryRaw` / `$executeRaw`) in `content.repository.ts` while still declaring full Prisma models/enums in `prisma/schema/platform.prisma`. This keeps offline `typecheck`, `lint`, `build`, and unit tests green before the Pre-PR Verification Gate runs `prisma generate`.

---

## 4. Existing Functionality & Components to Reuse

| Existing Component | Location | How Reused |
|---|---|---|
| Customer auth & status guards | `src/core/auth/require-auth.ts`, `src/core/auth/require-status.ts` | `requireAuth`, `requireStatus("read-only")` on `GET /api/v1/announcements/active` |
| Staff auth & RBAC | `src/core/auth/staff-auth.ts`, `src/core/auth/permissions.ts` | `requireStaff`, `requireStaffCan("content.manage")` on `/admin/v1/content/*` |
| Locale resolution | `src/core/http/locale.ts` | `req.locale` (`"ar" | "en"`, default `"ar"`) for announcement title localization & KB default locale |
| IP rate limiter | `src/core/http/rate-limit.ts` | `rateLimitByIp` with dedicated Redis prefixes (`"public-status"`, `"public-kb"`) |
| Request validation | `src/core/http/validate.ts` | `validate({ params, query, body })` with `.strict()` Zod schemas |
| Error handling & localization | `src/core/errors/app-error.ts`, `error-codes.ts`, `messages.{en,ar}.ts` | `AppError` + bilingual `ar`/`en` error messages |
| HTML sanitization | `sanitize-html` (installed) + pattern from `src/core/security/html-sanitizer.ts` | Dedicated KB allowlist sanitizer (`sanitizeKbHtml`) reusing `sanitize-html` |
| Redis client | `src/core/queue/connection.ts` | `redisConnection` for `status:public:v1` cache get/set/del |
| Database client & tenant scope | `src/core/db/client.ts`, `src/core/db/tenant-scope.ts` | `db`, `db.$transaction`, `PLATFORM_GLOBAL_MODELS` registration |
| Identity public helpers (wired at `api.ts`) | `src/modules/identity/index.ts` | `tenantRepository.findActiveProductCodes`, `getTenantKind`, `recordAudit` injected via composition root |
| Existing Prisma `Locale` enum | `prisma/schema/identity.prisma` | Reused directly by `KbArticle.locale` (no duplicate enum) |

---

## 5. Files / Modules to Create or Modify

### 5.1 Core & Schema Files to Modify (Stage 2 Only)
1. `prisma/schema/platform.prisma` — Add enums `StatusComponent`, `IncidentSeverity`, `AnnouncementAudience`, `KbProduct` and models `StatusIncident`, `Announcement`, `KbArticle`.
2. `prisma/migrations/<timestamp>_platform_content/migration.sql` — Hand-written MySQL 8.0.16+ DDL (`utf8mb4_0900_ai_ci`, enums, indexes, `MEDIUMTEXT`, `UNIQUE`, and `CHECK` constraints; plus `FULLTEXT ngram` if Q3=A).
3. `prisma/README.md` — Document the new tables, `CHECK` constraints, and indexes (preserving all existing sections).
4. `src/core/db/tenant-scope.ts` — Add `"StatusIncident"` and `"Announcement"` to `PLATFORM_GLOBAL_MODELS` (`"KbArticle"` is already listed).
5. `src/core/auth/permissions.ts` & `src/core/auth/permissions.test.ts` — Add `"content.manage"` to `StaffPermissionAction`, `ALL_STAFF_ACTIONS`, and `STAFF_PERMISSIONS_MATRIX` (per Q4).
6. `src/core/errors/error-codes.ts`, `src/core/errors/messages.en.ts`, `src/core/errors/messages.ar.ts` — Add content domain error codes (`INCIDENT_NOT_FOUND`, `INCIDENT_ALREADY_RESOLVED`, `ANNOUNCEMENT_NOT_FOUND`, `ANNOUNCEMENT_ALREADY_ENDED`, `KB_ARTICLE_NOT_FOUND`, `KB_SLUG_TAKEN`, `KB_ARTICLE_ALREADY_PUBLISHED`, `KB_ARTICLE_NOT_PUBLISHED`) with bilingual messages.
7. `src/apps/api.ts` — Wire `resolveAccountAudiences` (from `identity`'s `tenantRepository.findActiveProductCodes` + `getTenantKind`) and `recordAudit` into the content routers and mount:
   - Public routes (`GET /status`, `GET /kb`, `GET /kb/:slug`) on `customerRouter` (`/api/v1`)
   - Customer route (`GET /announcements/active`) on `customerRouter` (`/api/v1`)
   - Admin routes (`/content/incidents`, `/content/announcements`, `/content/kb`) on `staffRouter` (`/admin/v1`)

### 5.2 Platform Content Module Files to Fill / Create (Stage 2 Only)
*(None re-exported from `src/modules/platform/index.ts` unless needed — keeping `platform` dependency graph minimal and 0 cycles.)*
1. `src/modules/platform/content/content.types.ts` (new helper or inside `content.repository.ts`) — Domain types, constants (`STATUS_COMPONENTS`, `SEVERITY_RANK`), and DTO interfaces.
2. `src/modules/platform/content/markdown.ts` (new, if Q5=A) — Compact Markdown-to-HTML renderer + `sanitizeKbHtml` using `sanitize-html` with strict KB allowlist (links `rel="noopener noreferrer"`, `https`-only images, RTL `dir` support, zero scripts/styles/event handlers/unsafe URLs).
3. `src/modules/platform/content/status-cache.ts` (new, or inside `content.service.ts`) — Redis-backed status payload cache (`status:public:v1`, 60s TTL) with graceful in-memory fallback and `clearStatusCache()`.
4. `src/modules/platform/content/content.schemas.ts` — Strict Zod schemas (`.strict()`) for all public, customer, and admin params/query/body payloads.
5. `src/modules/platform/content/content.repository.ts` — Parameterized `Prisma.sql` data access for `status_incidents`, `announcements`, and `kb_articles`, including `SELECT ... FOR UPDATE` row-locking helpers and base64url keyset cursors.
6. `src/modules/platform/content/content.service.ts` — Business logic: status aggregation (`working` vs worst open severity), caching & invalidation, active announcement audience/window/locale filtering, KB publishing visibility & Markdown HTML sanitization, transactional admin mutations with `FOR UPDATE` + `recordAudit`.
7. `src/modules/platform/content/content.controller.ts` — Thin Express controllers delegating to `ContentService` and returning JSON responses.
8. `src/modules/platform/content/content.routes.ts` — Router factories: `createPublicContentRoutes`, `createCustomerContentRoutes`, `createAdminContentRoutes`.
9. `src/modules/platform/content/content.service.test.ts`, `src/modules/platform/content/content.routes.test.ts`, `src/modules/platform/content/markdown.test.ts` — Comprehensive Jest unit & supertest route test suites.

---

## 6. Integrations & Dependencies

- **Dependency Graph (`npm run check:circular` = 0 cycles):**
  ```mermaid
  flowchart LR
    API["src/apps/api.ts (Composition Root)"] --> Content["src/modules/platform/content/*"]
    API --> Identity["src/modules/identity/index.ts"]
    Content --> Core["src/core/* (auth, db, errors, http, logger, queue)"]
    Content -. "DI callbacks only (resolveAccountAudiences, recordAudit)" .-> API
  ```
- **Zero `platform → identity` imports:** `src/modules/platform/content/*` imports ONLY `src/core/*`, `@prisma/client`, `express`, `zod`, `sanitize-html`, and sibling files inside `content/`.
- **Account Audience Resolution (at `src/apps/api.ts`):**
  ```ts
  async function resolveAccountAudiences(tenantId?: string): Promise<AnnouncementAudience[]> {
    const audiences = new Set<AnnouncementAudience>(["all"]);
    if (!tenantId) return [...audiences]; // e.g., viewer account without tenant
    const [kind, products] = await Promise.all([
      getTenantKind(tenantId),
      tenantRepository.findActiveProductCodes(tenantId),
    ]);
    for (const product of products) {
      audiences.add(product); // "workspace" | "send" | "personal"
    }
    if (kind === "personal") {
      audiences.add("personal");
    }
    return [...audiences];
  }
  ```
- **No BullMQ queues or workers required:** All status, announcement, and KB operations are synchronous HTTP reads/writes; cache invalidation runs post-commit via Redis `DEL`.

---

## 7. Database & Prisma Schema Changes

### 7.1 Prisma Schema Additions (`prisma/schema/platform.prisma`)
```prisma
enum StatusComponent {
  mail
  web
  meetings
  api
  billing
}

enum IncidentSeverity {
  minor
  major
  critical
}

enum AnnouncementAudience {
  all
  workspace
  send
  personal
}

enum KbProduct {
  workspace
  send
  personal
  all
}

model StatusIncident {
  id         String           @id @default(uuid()) @db.Char(36)
  title      String           @db.VarChar(255)
  component  StatusComponent
  severity   IncidentSeverity
  startedAt  DateTime         @map("started_at") @db.DateTime(3)
  resolvedAt DateTime?        @map("resolved_at") @db.DateTime(3)
  createdAt  DateTime         @default(now()) @map("created_at") @db.DateTime(3)
  updatedAt  DateTime         @updatedAt @map("updated_at") @db.DateTime(3)

  @@index([resolvedAt, startedAt, id], map: "status_incidents_resolved_started_idx")
  @@index([component, resolvedAt], map: "status_incidents_component_resolved_idx")
  @@index([startedAt, id], map: "status_incidents_started_id_idx")
  @@map("status_incidents")
}

model Announcement {
  id        String               @id @default(uuid()) @db.Char(36)
  titleAr   String               @map("title_ar") @db.VarChar(255)
  titleEn   String               @map("title_en") @db.VarChar(255)
  body      String               @db.Text
  audience  AnnouncementAudience
  startsAt  DateTime             @map("starts_at") @db.DateTime(3)
  endsAt    DateTime?            @map("ends_at") @db.DateTime(3)
  createdAt DateTime             @default(now()) @map("created_at") @db.DateTime(3)
  updatedAt DateTime             @updatedAt @map("updated_at") @db.DateTime(3)

  @@index([audience, startsAt, endsAt], map: "announcements_audience_window_idx")
  @@index([startsAt, id], map: "announcements_starts_id_idx")
  @@map("announcements")
}

model KbArticle {
  id          String    @id @default(uuid()) @db.Char(36)
  slug        String    @unique(map: "kb_articles_slug_uq") @db.VarChar(160)
  locale      Locale
  title       String    @db.VarChar(255)
  body        String    @db.MediumText
  product     KbProduct
  publishedAt DateTime? @map("published_at") @db.DateTime(3)
  createdAt   DateTime  @default(now()) @map("created_at") @db.DateTime(3)
  updatedAt   DateTime  @updatedAt @map("updated_at") @db.DateTime(3)

  @@index([locale, product, publishedAt, id], map: "kb_articles_locale_product_published_idx")
  @@index([createdAt, id], map: "kb_articles_created_id_idx")
  @@map("kb_articles")
}
```
*(Subject to Q1 for `@@unique([slug, locale])`, Q2 for `bodyAr`/`bodyEn`, and Decision #1 for `createdAt`/`updatedAt`.)*

### 7.2 Hand-Written Migration SQL (`CHECK` Constraints & `FULLTEXT`)
Prepared in Stage 2 (**NOT** applied until an explicitly approved Pre-PR Verification Gate):
- Charset/collation: `DEFAULT CHARACTER SET utf8mb4 COLLATE utf8mb4_0900_ai_ci` on all three tables.
- `status_incidents`:
  - `CONSTRAINT status_incidents_title_non_empty_chk CHECK (CHAR_LENGTH(TRIM(title)) > 0)`
  - `CONSTRAINT status_incidents_resolved_after_started_chk CHECK (resolved_at IS NULL OR resolved_at >= started_at)`
- `announcements`:
  - `CONSTRAINT announcements_titles_non_empty_chk CHECK (CHAR_LENGTH(TRIM(title_ar)) > 0 AND CHAR_LENGTH(TRIM(title_en)) > 0)`
  - `CONSTRAINT announcements_body_non_empty_chk CHECK (CHAR_LENGTH(TRIM(body)) > 0)`
  - `CONSTRAINT announcements_window_chk CHECK (ends_at IS NULL OR ends_at >= starts_at)`
- `kb_articles`:
  - `CONSTRAINT kb_articles_slug_non_empty_chk CHECK (CHAR_LENGTH(TRIM(slug)) > 0)`
  - `CONSTRAINT kb_articles_title_non_empty_chk CHECK (CHAR_LENGTH(TRIM(title)) > 0)`
  - `CONSTRAINT kb_articles_body_non_empty_chk CHECK (CHAR_LENGTH(TRIM(body)) > 0)`
  - If Q3=A: `FULLTEXT KEY kb_articles_search_ft (title, body) WITH PARSER ngram`

### 7.3 Database Operations Forbidden in Stage 1 & Stage 2
- `prisma migrate deploy`, `prisma migrate dev`, `prisma generate`, `db:seed`, `db push`, and live DB integration tests will **NOT** be executed during Stage 1 or Stage 2. They will be proposed in a separate Pre-PR Verification Gate after Stage 2 completes.

---

## 8. API Endpoints & Validation Changes

### 8.1 Public & Customer Endpoints (`/api/v1`)

| Method | Full Mounted Path | Auth & Guards | Rate Limit | Query / Params | Response Summary |
|---|---|---|---|---|---|
| `GET` | `/api/v1/status` | Public (none) | `rateLimitByIp(60_000, 120, "public-status")` | Empty query (`.strict()`) | `200`: `{ overallStatus, components: [{ component, status, openIncidentTitles }], openIncidents, pastIncidents, generatedAt }` |
| `GET` | `/api/v1/announcements/active` | `requireAuth`, `requireStatus("read-only")` | — | Empty query (`.strict()`, allows `?locale=` via `localeMiddleware` or keep `?locale=` optional in query schema!) | `200`: `{ items: [{ id, title, body, audience, startsAt, endsAt }] }` |
| `GET` | `/api/v1/kb` | Public (none) | `rateLimitByIp(60_000, 120, "public-kb")` | `?locale=ar\|en&product=workspace\|send\|personal\|all&q=&limit=1..100&cursor=` (`.strict()`) | `200`: `{ items: [{ id, slug, locale, title, product, publishedAt }], nextCursor }` |
| `GET` | `/api/v1/kb/:slug` | Public (none) | `rateLimitByIp(60_000, 120, "public-kb")` | `:slug` (`^[a-z0-9]+(?:-[a-z0-9]+)*$`, 2..160), optional `?locale=` | `200`: `{ id, slug, locale, title, body, bodyHtml, product, publishedAt }`; `404` if missing or unpublished |

*(Important validation detail: because `localeMiddleware` supports `?locale=ar|en` on any request, `GET /api/v1/announcements/active` and `GET /api/v1/status` query schemas should allow optional `locale: z.enum(["ar", "en"]).optional()` inside `.strict()` so callers passing `?locale=en` are not rejected with `422`!)*

### 8.2 Staff Admin Endpoints (`/admin/v1/content/*`)
All routes require `[requireStaff, requireStaffCan("content.manage")]`.

| Method | Full Mounted Path | Params / Query | Request Body (`.strict()`) | Success Status & Behavior |
|---|---|---|---|---|
| `GET` | `/admin/v1/content/incidents` | `?component=&severity=&open=true\|false&limit=&cursor=` | None | `200 { items, nextCursor }` |
| `POST` | `/admin/v1/content/incidents` | None | `{ title, component, severity, startedAt? }` | `201` Open incident + `audit_log` + clear status cache |
| `PATCH` | `/admin/v1/content/incidents/:id` | `:id` (UUID) | `{ title?, component?, severity?, startedAt? }` (at least 1 field) | `200` Update incident + `audit_log` (before/after) + clear status cache |
| `POST` | `/admin/v1/content/incidents/:id/resolve` | `:id` (UUID) | `{ resolvedAt? }` (optional empty `{}`) | `200` Resolve incident (`409` if already resolved; `422` if `resolvedAt < startedAt`) + `audit_log` + clear status cache |
| `GET` | `/admin/v1/content/announcements` | `?audience=&active=true\|false&limit=&cursor=` | None | `200 { items, nextCursor }` |
| `POST` | `/admin/v1/content/announcements` | None | `{ titleAr, titleEn, body, audience, startsAt, endsAt? }` (`endsAt > startsAt` if provided) | `201` Create announcement + `audit_log` + clear status cache |
| `PATCH` | `/admin/v1/content/announcements/:id` | `:id` (UUID) | `{ titleAr?, titleEn?, body?, audience?, startsAt?, endsAt? }` (at least 1 field; effective `endsAt > startsAt`) | `200` Update announcement + `audit_log` (before/after) + clear status cache |
| `POST` | `/admin/v1/content/announcements/:id/end` | `:id` (UUID) | `{}` (empty) | `200` End announcement (`409` if already ended) + `audit_log` + clear status cache |
| `GET` | `/admin/v1/content/kb` | `?locale=&product=&published=true\|false&limit=&cursor=` | None | `200 { items, nextCursor }` (includes drafts) |
| `GET` | `/admin/v1/content/kb/:id` | `:id` (UUID) | None | `200` Full article (including draft, `body`, `bodyHtml`) |
| `POST` | `/admin/v1/content/kb` | None | `{ slug, locale, title, body, product, publishedAt? }` | `201` Create article (`409 KB_SLUG_TAKEN` on duplicate) + `audit_log` + clear status cache |
| `PATCH` | `/admin/v1/content/kb/:id` | `:id` (UUID) | `{ slug?, locale?, title?, body?, product? }` (at least 1 field) | `200` Edit article (`409 KB_SLUG_TAKEN` on duplicate) + `audit_log` + clear status cache |
| `POST` | `/admin/v1/content/kb/:id/publish` | `:id` (UUID) | `{ publishedAt? }` (optional; defaults to `now()`) | `200` Set `published_at` (`409` if already published when no schedule override) + `audit_log` + clear status cache |
| `POST` | `/admin/v1/content/kb/:id/unpublish` | `:id` (UUID) | `{}` (empty) | `200` Clear `published_at = null` (`409` if already unpublished) + `audit_log` + clear status cache |

### 8.3 Validation Highlights
- All Zod schemas use `.strict()` (unknown fields → `422 VALIDATION_FAILED`).
- `title`, `titleAr`, `titleEn`: trimmed non-empty strings, max `255` chars.
- `announcements.body`: trimmed non-empty string, max `10_000` chars.
- `kb_articles.body`: trimmed non-empty string, max `200_000` chars.
- `kb_articles.slug`: trimmed + lowercased, regex `/^[a-z0-9]+(?:-[a-z0-9]+)*$/`, length `2..160`.
- Datetime fields (`startedAt`, `resolvedAt`, `startsAt`, `endsAt`, `publishedAt`): ISO-8601 datetime strings with timezone offset (`z.string().datetime({ offset: true })`), parsed to UTC `Date`.
- Cursor params validated on decode; malformed cursors throw `422 VALIDATION_FAILED` (`{ field: "cursor" }`).

---

## 9. Authentication, Authorization, Security & Tenant Isolation

1. **Public endpoints (`GET /api/v1/status`, `GET /api/v1/kb`, `GET /api/v1/kb/:slug`):**
   - No authentication required; rate-limited per IP via `rateLimitByIp`.
   - Zero tenant/customer/staff data returned; unpublished KB drafts return `404` identically to missing slugs (no draft enumeration).
   - KB Markdown rendered to HTML is strictly sanitized via `sanitize-html`:
     - Allowed tags: `h1`–`h6`, `p`, `br`, `hr`, `blockquote`, `pre`, `code`, `ul`, `ol`, `li`, `strong`, `b`, `em`, `i`, `del`, `s`, `a`, `img`, `table`, `thead`, `tbody`, `tr`, `th`, `td`, `div`, `span`.
     - Allowed attributes: `a: ["href", "title", "rel"]`, `img: ["src", "alt", "title"]`, `p/div/span: ["dir"]`, `code: ["class"]` (restricted to `language-*` if desired, or omitted).
     - Allowed schemes: `http`, `https`, `mailto` for links; `https`-only for `img`; `allowProtocolRelative: false`; `a` forced to `rel="noopener noreferrer"`; `<script>`, `<style>`, `<iframe>`, `<object>`, `on*`, `style`, `javascript:`, `data:` completely stripped.
2. **Customer announcements (`GET /api/v1/announcements/active`):**
   - Requires valid customer session (`requireAuth` → `401` when missing/invalid/expired; `requireStatus("read-only")`).
   - Account products come strictly from the server-side `resolveAccountAudiences(ctx.actor.tenantId)` callback wired in `src/apps/api.ts` (never from client query/body/headers).
   - Platform-wide table (`Announcement` in `PLATFORM_GLOBAL_MODELS`); no cross-tenant data leakage because announcements contain no tenant-specific fields.
3. **Admin endpoints (`/admin/v1/content/*`):**
   - Protected by `requireStaff` (both at router level in `api.ts` and per-route) + `requireStaffCan("content.manage")`.
   - Customer tokens are rejected with `403 FORBIDDEN`; missing/invalid tokens return `401 UNAUTHORIZED`; disabled staff or staff with `mustChangePassword = true` return `403`.
   - Every mutation records an append-only `audit_log` entry (`actor_staff_id = ctx.actor.staffId`, `tenant_id = null`, `before`, `after`, `ip`).
4. **Parameterized SQL:** Every query uses `Prisma.sql` bound parameters — zero string interpolation into SQL.

---

## 10. Concurrency Risks, Invariants, Locking, Constraints & Retry Strategy

| Shared Resource / Invariant | Possible Race Condition | Protection (Locking + Constraints) | Deadlock / Retry Handling |
|---|---|---|---|
| `kb_articles.slug` uniqueness | Two staff create or rename articles to the same slug concurrently | DB `UNIQUE INDEX kb_articles_slug_uq (slug)` (authoritative) + map MySQL `1062` / Prisma `P2002` → `409 KB_SLUG_TAKEN`. | No blind retry; deterministic `409` response. |
| Incident edit / resolve state transition (`resolved_at IS NULL -> non-null`, `resolved_at >= started_at`) & accurate `audit_log.before` | Two staff concurrently resolve or edit the same incident | `SELECT ... FROM status_incidents WHERE id = ? FOR UPDATE` inside the same `db.$transaction` covering validation, `UPDATE`, and `audit_log` insert through commit/rollback. Plus DB `CHECK (resolved_at IS NULL OR resolved_at >= started_at)`. | Single-row PK lock only; does not touch `L1..L8` tables (zero cross-table lock-order conflict). |
| Announcement edit / end transition (`ends_at >= starts_at`, no double-end) & accurate `audit_log.before` | Two staff concurrently end or edit the same announcement | `SELECT ... FROM announcements WHERE id = ? FOR UPDATE` inside the same `db.$transaction` covering validation, `UPDATE`, and `audit_log` insert. Plus DB `CHECK (ends_at IS NULL OR ends_at >= starts_at)`. | Single-row PK lock only; zero `L1..L8` interaction. |
| KB article edit / publish / unpublish transition & accurate `audit_log.before` | Two staff concurrently publish, unpublish, or edit the same article | `SELECT ... FROM kb_articles WHERE id = ? FOR UPDATE` inside the same `db.$transaction` covering validation, `UPDATE`, and `audit_log` insert. | Single-row PK lock only; zero `L1..L8` interaction. |
| Public status cache consistency (`status:public:v1`) | Concurrent read misses during an admin update | Cache invalidation runs **strictly post-commit** (never inside the uncommitted tx) and clears both Redis and in-memory fallback; `60s` TTL bounds any transient read-vs-commit overlap. | Redis cache failures degrade gracefully to direct DB read (logged as warning; never fail HTTP 200). |

---

## 11. Error Handling, Logging & Background-Job Behavior

- **Errors:** All domain errors use `AppError` with registered `ERROR_CODES` and localized `messages.en.ts` / `messages.ar.ts` entries:
  - `404`: `INCIDENT_NOT_FOUND`, `ANNOUNCEMENT_NOT_FOUND`, `KB_ARTICLE_NOT_FOUND` (and `NOT_FOUND` for unpublished public KB slug).
  - `409`: `INCIDENT_ALREADY_RESOLVED`, `ANNOUNCEMENT_ALREADY_ENDED`, `KB_SLUG_TAKEN`, `KB_ARTICLE_ALREADY_PUBLISHED`, `KB_ARTICLE_NOT_PUBLISHED`.
  - `422`: `VALIDATION_FAILED` (invalid Zod payload, invalid cursor, `resolvedAt < startedAt`, `endsAt <= startsAt`).
  - `401`/`403`: standard auth/RBAC errors from `requireAuth`, `requireStatus`, `requireStaff`, `requireStaffCan`.
  - `429`: `RATE_LIMIT_EXCEEDED` from `rateLimitByIp`.
- **Logging:** Structured Pino logging (`src/core/logger/logger.ts`) for cache read/write/clear fallback warnings only; never log tokens or secrets.
- **Background jobs:** None required (`N/A`).

---

## 12. Automated Testing Strategy

### 12.1 Unit & Route Tests (Permitted in Stage 2 — Offline Jest)
1. **`src/modules/platform/content/markdown.test.ts`:**
   - Converts Markdown headings, paragraphs, lists, bold/italic, links, code blocks, blockquotes, and tables to HTML.
   - Strips `<script>`, `<style>`, `<iframe>`, `onerror`/`onclick`, `javascript:` links, `data:` images, and `http:` images while preserving `https:` images, `dir="rtl"` Arabic content, and `rel="noopener noreferrer"` on links.
2. **`src/modules/platform/content/content.service.test.ts`:**
   - **Status calculation:** all 5 components return `working` when no open incidents exist; opening a `critical` `mail` incident makes `mail` report `critical` (and other 4 `working`); multiple open incidents on one component pick highest severity (`critical > major > minor`); resolving the incident returns `mail` to `working` and moves it to `pastIncidents`; status response is cached and cleared after admin mutations.
   - **Announcements:** returns only rows with `starts_at <= now` and (`ends_at IS NULL` or `ends_at > now`); Workspace user sees only `all` and `workspace` (never `send` or `personal`); Personal tenant sees `all` and `personal`; multi-product (`workspace` + `send`) sees `all`, `workspace`, `send`; viewer (no tenant) sees `all` only; title follows request locale (`ar` → `title_ar`, `en` → `title_en`).
   - **Knowledge Base:** public list returns only published articles (`published_at IS NOT NULL AND published_at <= now`) matching locale and `product` or `all` with cursor pagination (`items`, `nextCursor`); future `published_at` or `null` returns `404` on `GET /api/v1/kb/:slug`; duplicate slug maps `P2002`/errno `1062` to `409 KB_SLUG_TAKEN`; sanitized `bodyHtml` strips XSS.
   - **Admin lifecycle & audit:** every admin mutation (incident open/edit/resolve, announcement create/edit/end, KB create/edit/publish/unpublish) executes inside a transaction, locks row `FOR UPDATE` on updates, writes exactly 1 `audit_log` row with `actor_staff_id`, `tenant_id: null`, `before`, and `after`, and clears the status cache; double-resolve / double-end / double-publish / unpublish-draft return `409`; `resolvedAt < startedAt` and `endsAt <= startsAt` return `422`.
3. **`src/modules/platform/content/content.routes.test.ts` (Supertest against Express routers):**
   - `GET /api/v1/status` works without any token (`200`), returns all 5 components, and enforces IP rate limit (`429` after threshold).
   - `GET /api/v1/announcements/active` returns `401` without a token, `200` with a valid customer session cookie, respects `Accept-Language: en` vs `ar`, and filters by account audience.
   - `GET /api/v1/kb` and `GET /api/v1/kb/:slug` work without a token, paginate with `limit`/`cursor`, and return `404` for unpublished or missing articles.
   - `/admin/v1/content/*` rejects unauthenticated calls with `401`, rejects customer tokens with `403`, rejects unauthorized staff roles with `403`, and succeeds for authorized staff (`super_admin`), enforcing `.strict()` Zod validation (`422` on unknown fields).
4. **Permissions test update:** `src/core/auth/permissions.test.ts` verifies `content.manage` RBAC.
5. **Offline Stage 2 verification commands:**
   - `npx prisma validate`
   - `npm run check:circular` (must report `0` cycles)
   - `npm run typecheck`
   - `npm run lint`
   - `npm run build`
   - Jest suites for `content` and `permissions`

### 12.2 Checks Deferred to Separate Pre-PR Verification Gate
- `prisma migrate deploy` (against explicitly authorized non-production MySQL test DB)
- `prisma generate`
- Real MySQL integration test verifying `CHECK` constraints, `UNIQUE (slug)` race under parallel inserts, `FOR UPDATE` locking, `FULLTEXT ngram` search (if Q3=A), and real Redis cache set/get/del (`status:public:v1`).

---

## 13. Documentation Deliverables (Stage 2 Only)

1. `AGENT/features/platform-content/IMPLEMENTATION_REPORT.md` — Full report including all required sections plus the 4 mandatory history sections (Questions & Answers, Problems & Resolutions, Decisions & Changes History, All Changes & Modifications History).
2. `AGENT/PR/platform-content.md` — Standardized 10-section PR description (no links to `IMPLEMENTATION_PLAN.md`).
3. `AGENT/features/platform-content/HANDOFF.md` — Updated 12-section handoff with verified Git state, commands, results, and approval boundaries.
4. `docs/postman/Mail-Real all team.postman.json` — Targeted updates for all added public, customer, and admin content endpoints (validated as clean JSON; no secrets).
5. `prisma/README.md` — Section documenting `status_incidents`, `announcements`, `kb_articles` constraints and indexes.
6. `AGENT/project-context/MODULE_DEPENDENCIES.md` & `AGENT/project-context/API_ARCHITECTURE.md` (if needed) — Document the `platform/content/` DI wiring at `src/apps/api.ts` and new public/customer/admin route surfaces.

---

## 14. Implementation Order & Dependencies (After Explicit Stage 1 Approval)

1. **Pre-Implementation Git Workflow:** Preserve existing user work on `feat/monitoring-alerts-infrastructure` per Q6, `git fetch origin main`, create the user-named feature branch from `origin/main`, and verify clean branch state.
2. **Schema & Core Foundations:**
   - Update `prisma/schema/platform.prisma`, author migration SQL, update `prisma/README.md`.
   - Update `src/core/db/tenant-scope.ts` (`StatusIncident`, `Announcement`).
   - Update `src/core/auth/permissions.ts` (+ `permissions.test.ts`).
   - Add bilingual error codes/messages in `src/core/errors/{error-codes,messages.en,messages.ar}.ts`.
3. **Content Module Core:**
   - Implement `markdown.ts` (Markdown renderer + `sanitize-html` KB allowlist) and `markdown.test.ts`.
   - Implement `status-cache.ts` (Redis + test/resilience fallback).
   - Implement `content.schemas.ts` (strict Zod schemas).
   - Implement `content.repository.ts` (parameterized `Prisma.sql`, `FOR UPDATE` locks, keyset cursors).
   - Implement `content.service.ts` (status computation, active announcements, KB queries, admin mutations + `recordAudit` + post-commit cache invalidation).
   - Implement `content.controller.ts` and `content.routes.ts`.
4. **Composition Root Wiring:**
   - Wire `resolveAccountAudiences` and `recordAudit` in `src/apps/api.ts` and mount public, customer, and admin content routers.
5. **Automated Tests & Offline Checks:**
   - Write and run `markdown.test.ts`, `content.service.test.ts`, `content.routes.test.ts`, `permissions.test.ts`.
   - Run `npx prisma validate`, `npm run check:circular`, `npm run typecheck`, `npm run lint`, `npm run build`.
6. **Documentation & Postman Updates:**
   - Update `docs/postman/Mail-Real all team.postman.json` and validate JSON.
   - Update `AGENT/project-context/` as appropriate.
   - Write `AGENT/features/platform-content/IMPLEMENTATION_REPORT.md`, `AGENT/PR/platform-content.md`, and `AGENT/features/platform-content/HANDOFF.md`.
   - **Hard stop** before any Git commit/push or DB/Prisma execution.

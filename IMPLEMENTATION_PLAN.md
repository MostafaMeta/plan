# Implementation Plan — Platform Content (Status Page, Announcements & Knowledge Base)

**Feature Folder:** `AGENT/features/platform-content/`
**Target Module:** `src/modules/platform/content/`
**Target Git Branch:** `feat/platform-content` (from fetched & verified `origin/main` — **NOT YET CREATED**, blocked until Monitoring workspace is confirmed clean and Stage 2 is separately authorized)
**Workflow Stage:** Stage 1 — Finalized (All Decisions Confirmed; Awaiting Clean Monitoring Workspace Confirmation & Separate Stage 2 Authorization)
**Last Updated:** 2026-12-08
**Status:** Stage 1 Finalized — Zero Remaining Plan Ambiguities; Awaiting Stage 2 Authorization

---

## 1. Scope, Requirements & Acceptance Criteria

### 1.1 Business Scope
Implement the Platform Content module (`src/modules/platform/content/`) covering the four capabilities defined in `Mail_Real_BRD_v1.8` (§5.2, §15, §16 Content, §17, §20 Phase 5, §29, §32, §34, `FR-ADM-02`, `BR-21`, `BR-26`, `L-11`), `Mail_Real_Schema_Lessons`, `Schema_Guides/Schema_platform`, `Mail_Real_Backend_Architecture` (§4, §5, §15), and `MailReal-Desktop-Complete.html` (screens `0.6`, `13.2`, `11.13`, `8.1`, `8.11`):

1. **Public Platform Status Page (`GET /api/v1/status` & `GET /api/v1/status/incidents`):**
   - Unauthenticated, public endpoints carrying zero customer/tenant PII.
   - `GET /api/v1/status`: returns all five platform components (`mail`, `web`, `meetings`, `api`, `billing`) in fixed order with each component's current state (`working` when no open incident exists for that component; otherwise the highest severity among its open incidents: `critical > major > minor`), multiple simultaneous open incidents allowed per component, open incident details/titles, a bounded initial page of past (resolved) incidents, and `pastIncidentsNextCursor` for independent history pagination.
   - `GET /api/v1/status/incidents`: independent cursor-paginated endpoint (`{ items, nextCursor }`, limit `1..100`, default `20`) for retrieving older resolved incidents (`resolved_at IS NOT NULL`, deterministic `started_at DESC, id DESC`).
   - `GET /api/v1/status` is cached in Redis (`status:public:v1`, 60s TTL, graceful fallback) and invalidated **only** after successful incident mutations that can affect status (post-commit). Both public status endpoints are behind `rateLimitByIp` (`storePrefix: "public-status"`).

2. **In-App Dashboard Announcements (`GET /api/v1/announcements/active`):**
   - Signed-in customer endpoint (`requireAuth`, `requireStatus("read-only")`; no token → `401`).
   - Uses one consistent request timestamp `now` to filter `starts_at <= now` AND `(ends_at IS NULL OR ends_at > now)`.
   - Matches `audience = 'all'` (all customer account types including personal) OR any active product of the authenticated user's **current tenant** (`tenant_products` where `deactivated_at IS NULL`; `tenants.kind = 'personal'` maps to `personal`). Never combines products from unrelated tenants.
   - Localizes **both** title (`title_ar` / `title_en`) and body (`body_ar` / `body_en`) according to the resolved request locale (`req.locale`, default `ar`) — Confirmed **Q2 = Option B**.
   - Strict Architecture §5 compliance: `src/modules/platform/content/` never imports `src/modules/identity/` and never queries Identity tables; `resolveAccountAudiences` is injected at `src/apps/api.ts`.

3. **Public Knowledge Base (`GET /api/v1/kb`, `GET /api/v1/kb/:slug`):**
   - Public endpoints (no sign-in required), behind `rateLimitByIp` (`storePrefix: "public-kb"`).
   - `GET /api/v1/kb?locale=&product=&q=&limit=&cursor=`: cursor-paginated (`{ items, nextCursor, resolvedLocale, fallbackApplied }`, limit `1..100`, default `20`), published-only (`published_at IS NOT NULL AND published_at <= now`), preserves product visibility (`product` + `all`) and optional parameterized `LIKE` search (`?q=`) across `title` and `body` — Confirmed **Q3 = Option B**. Implements page-one `ar → en` fallback with cursor-pinned locale & filter context across subsequent pages — Confirmed **R1-L = Option L2**.
   - `GET /api/v1/kb/:slug`: globally unique slug (`UNIQUE (slug)`, Confirmed **Q1 = Option A**), returns the published article identified by `:slug` regardless of whether its stored `locale` matches the requested `locale` / `Accept-Language` (no locale-mismatch rejection and no cross-slug translation fallback — Confirmed **R1-D = Option D2**), while preserving published-only (`published_at IS NOT NULL AND published_at <= now`) and product-visibility rules; returns `404` for missing, unpublished, or product-inaccessible articles.
   - Markdown-to-HTML pipeline using `marked` + `sanitize-html` (Confirmed **Q5 = Option B**), returning both `body` (original Markdown) and `bodyHtml` (sanitized HTML).

4. **Staff Admin Content Management (`/admin/v1/content/*`):**
   - Behind `requireStaff` + resource-specific `requireStaffCan(...)` using the existing `STAFF_PERMISSIONS_MATRIX` (Confirmed **Q4 — Split Permissions**):
     - `content.incidents.manage` (`super_admin` only; `support` denied)
     - `content.announcements.manage` (`super_admin`, `support`)
     - `content.kb.manage` (`super_admin`, `support`)
   - Customer tokens are always rejected (`403 FORBIDDEN`); unauthenticated requests return `401 UNAUTHORIZED`.
   - **Incidents:** list, open, edit, resolve (no reopen workflow — verified absent from BRD & Desktop UI).
   - **Announcements:** list, create, edit, end.
   - **KB Articles:** list, get, create, edit (preserves published state), publish (`published_at` set), unpublish (`published_at` cleared).
   - Every successful admin mutation atomically writes exactly one `audit_log` row (`actor_staff_id`, `tenant_id = null`, `before`, `after`) inside the same DB transaction (`FR-ADM-02`, `BR-21`). Failed mutations write no audit row and do not clear cache.

### 1.2 Explicit Scope Boundaries (Out of Scope)
- **Availability / 99.9% Monthly SLA Boundary (Explicitly Excluded):**
  - This task implements **only** the public Status Page and incident-management workflow described above.
  - It does **not** implement, compute, or claim 99.9% monthly availability, uptime percentages, synthetic probes/monitoring, downtime-duration math, or SLA credit reports.
  - Incident records alone do not prove 99.9% availability; `GET /api/v1/status` will **not** return invented uptime percentage fields.
- **Launch KB Content (`§34`):** The 20 launch articles are content work, not code. Seeds add **no** articles, **no** announcements, and **no** incidents. Empty content tables must work cleanly (`status` → all 5 `working`; `announcements/active` → `[]`; `kb` → `{ items: [], nextCursor: null }`).
- **Automatic Email Templates (`§16 Content`):** Already implemented in `src/modules/platform/notifications/`. Out of scope.
- **Incident Reopening:** Not present in BRD, Schema Lessons, or Desktop UI (`11.13`). Not implemented.
- **Scheduled Maintenance Toggle (`13.2`):** Static frontend page linking to `/status`; no extra backend toggle in scope.

### 1.3 Acceptance Criteria
1. `GET /api/v1/status` without a token returns all five components (`mail`, `web`, `meetings`, `api`, `billing`) as `working` when tables are empty; after staff opens a `critical` `mail` incident, `mail` reports `critical`; with multiple open incidents (`minor` + `critical`), `mail` reports `critical`; after resolve, `mail` reports `working` and the incident appears in resolved history (`pastIncidents` / `GET /api/v1/status/incidents`).
2. A Workspace user sees only announcements with `audience` in `['all', 'workspace']`, only within their active time window (`starts_at <= now` and `ends_at IS NULL OR ends_at > now`), with both `title` and `body` localized to the request language (`ar`/`en`). Personal users see `all` and `personal`. No token returns `401`.
3. Public KB endpoints (`GET /api/v1/kb`, `GET /api/v1/kb/:slug`) expose only published articles (`published_at IS NOT NULL AND published_at <= now`), honor product visibility (`product` + `all`), optional parameterized `LIKE` `?q=` search, cursor pagination `{ items, nextCursor, resolvedLocale, fallbackApplied }` with page-one `ar → en` fallback pinned across subsequent cursor pages (Option L2), return published `:slug` regardless of requested locale without cross-slug lookup (Option D2), and return both `body` and sanitized `bodyHtml`; missing, unpublished, or product-inaccessible slugs return `404`; duplicate slugs return `409`.
4. Staff RBAC enforces split permissions (`super_admin` → all 3; `support` → announcements & KB only, `403` on incidents; other staff roles → `403`; customer tokens → `403`). Every successful admin mutation writes one atomic `audit_log` row (`actor_staff_id`, `tenant_id = null`, `before`, `after`). Status cache is cleared post-commit **only** on status-relevant incident mutations (never on announcements/KB or failed writes).

---

## 2. Review Findings, Authoritative Re-Inspection & Verification of All 12 Pre-Implementation Checks

### 2.1 Git & Repository State Verification
- **Current branch:** `feat/monitoring-alerts-infrastructure` (`HEAD = ecf1b006cf63c862d49b11aeaa1e50c569156075`) with uncommitted tracked and untracked Monitoring changes (untouched).
- **`origin/main`:** `a6636aa344195a7d278325eb7a8d7f267a030428` (`Merge pull request #79 from metasoftware-2030/ci/docker-image`).
  - `src/modules/platform/content/` has 5 empty `.ts` files + 1 `test.todo` placeholder.
  - `prisma/schema/platform.prisma` ends at `CannedReply`; none of `status_incidents`, `announcements`, `kb_articles` exist.
  - Latest migration on `origin/main`: `20261209120200_drive_permissions_share_links`.
  - `src/core/db/tenant-scope.ts` lists `"KbArticle"` in `PLATFORM_GLOBAL_MODELS` (line 26), but lacks `"StatusIncident"` and `"Announcement"`.
- **Branch Strategy (Confirmed Q6):** Do **not** create a worktree or switch/create branches while Monitoring is dirty. Wait for explicit confirmation that the Monitoring workspace is clean, then run `git fetch origin main`, create `feat/platform-content` from verified `origin/main`, and verify/report branch name, base commit, and clean working tree before editing any file.

### 2.2 Verification of All 12 Section-5 Items Against Authoritative Sources

| # | Verification Item | Authoritative Sources Inspected | Verified Finding |
|---|---|---|---|
| **1** | Incident reopening support | `brd_extracted.txt` (§16, §17), `schema_lessons.txt` (lines 5222–5245), `MailReal-Desktop-Complete.html` (`0.6`, `11.13`) | **Not supported.** Zero mentions of reopening (`إعادة فتح` = 0 matches). Requirements list only `list, open, edit, resolve`. Do not invent a reopen endpoint; `PATCH` cannot clear `resolved_at`, and resolving an already-resolved incident returns `409 INCIDENT_ALREADY_RESOLVED`. |
| **2** | Incident list & history pagination | `architecture.txt` (§15), `pagination.ts`, `audit.repository.ts`, `team-alert.repository.ts` | Admin `GET /admin/v1/content/incidents` and public history `GET /api/v1/status/incidents` both use `{ items, nextCursor }` with `limit` `1..100` (default `20`) and deterministic keyset ordering `(started_at DESC, id DESC)`. `GET /api/v1/status` returns a bounded initial page (20) of resolved incidents plus `pastIncidentsNextCursor`. |
| **3** | Public status ordering & contract | `schema_lessons.txt` (lines 5234–5240), `MailReal-Desktop-Complete.html` (`0.6`) | Fixed component order: `["mail", "web", "meetings", "api", "billing"]`. Component state = `"working"` if no open incident (`resolved_at IS NULL AND started_at <= now`), else worst open severity (`critical > major > minor`). `openIncidents` and `pastIncidents` ordered `started_at DESC, id DESC`. Top-level `overallStatus` = worst component state. No fabricated uptime %. |
| **4** | KB detail & list locale behavior and English fallback | `locale.ts`, `schema_lessons.txt` (lines 5193–5220), Confirmed Q1 (`UNIQUE (slug)`), Confirmed **R1-D = Option D2**, Confirmed **R1-L = Option L2** | `localeMiddleware` resolves `req.locale` from `?locale=` → `x-locale`/`locale` → `Accept-Language` → default `"ar"`. Under global `UNIQUE (slug)` (no translation-group column): **Detail (`GET /api/v1/kb/:slug`, Option D2)** returns the published, product-visible article identified by `:slug` regardless of its stored `locale` (no locale-mismatch rejection and no cross-slug fallback). **List (`GET /api/v1/kb`, Option L2)** evaluates `ar → en` fallback strictly on page 1 (no cursor) after applying `product` and `q` filters, reports `resolvedLocale` and `fallbackApplied`, and pins the resolved locale + filter context in the cursor so subsequent pages never re-evaluate fallback or switch languages. |
| **5** | Announcement translation completeness | `schema_lessons.txt` (lines 5246–5270), Confirmed Q2 (`body_ar` / `body_en`) | Both `title_ar`, `title_en`, `body_ar`, `body_en` are `NOT NULL` with DB `CHECK (CHAR_LENGTH(TRIM(...)) > 0)` and required non-empty Zod fields. Incomplete translations are rejected at create/edit time (`422`), so every published/active announcement always has complete `ar` and `en` text. No silent incomplete fallback exists. |
| **6** | Product & tenant context at API composition root | `src/apps/api.ts`, `require-auth.ts`, `ctx.ts`, `identity/index.ts`, `identity.public.ts`, `tenant.repository.ts` | `requireAuth` populates `req.ctx.actor.tenantId` exclusively from the authenticated session's single tenant (undefined for viewer accounts). `identity/index.ts` already exports `getTenantKind(tenantId)` and `tenantRepository.findActiveProductCodes(tenantId)` (`where: { tenantId, deactivatedAt: null }`). `api.ts` wires `resolveAccountAudiences(tenantId)` using strictly that single tenant's active products + `personal` when `kind === "personal"` + `"all"`. Zero cross-tenant combination, zero `platform → identity` import. |
| **7** | Staff permission registration & role assignment | `permissions.ts`, `staff-auth.ts`, `permissions.test.ts` | `requireStaffCan(action)` checks `actor?.kind === "staff" && staffCan(actor.staffRole, action)` backed by `STAFF_PERMISSIONS_MATRIX` (default-deny). Adding `content.incidents.manage`, `content.announcements.manage`, and `content.kb.manage` to `StaffPermissionAction` & `ALL_STAFF_ACTIONS`, and granting only `content.announcements.manage` + `content.kb.manage` to `support`, fits the existing architecture cleanly with zero custom auth code. |
| **8** | Audit transaction API & snapshot conventions | `audit.service.ts`, `audit.repository.ts`, `setting.service.ts`, `support.service.ts` | `recordAudit(tx, ctx, { tenantId: null, action, targetType, targetId, before, after, ip })` (exported from `identity/index.ts` and injected via `api.ts`) inserts inside the caller's `db.$transaction`, sets `actor_staff_id = ctx.actor.staffId`, enforces `audit_log_at_most_one_actor_chk`, and runs `redactSensitiveData`. Failed transactions roll back the audit row automatically. |
| **9** | Redis cache & rate-limit fallback conventions | `connection.ts`, `api-key-auth.ts`, `rate-limit.ts` | `redisConnection` uses `lazyConnect: env.NODE_ENV === "test"`. `api-key-auth.ts` checks `redisConnection.status === "ready" || redisConnection.status === "connect"` inside `try/catch` + `logger.warn` fallback to DB. `rateLimitByIp` uses `RedisStore` (`rl:<prefix>:`) in non-test mode and memory store in `NODE_ENV === "test"`. `status-cache.ts` follows this exact pattern. |
| **10** | MySQL & Prisma conventions (`MediumText`, `CHECK`, timestamps) | `prisma/README.md`, `platform.prisma`, `20261206120000_.../migration.sql` | MySQL 8.0.16+, `InnoDB`, `utf8mb4_0900_ai_ci`, UTC `DATETIME(3)`, `created_at DATETIME(3) NOT NULL DEFAULT CURRENT_TIMESTAMP(3)`, `updated_at DATETIME(3) NOT NULL` (`@updatedAt`), `@db.MediumText` → `MEDIUMTEXT NOT NULL`, hand-written `CHECK`s inside `CREATE TABLE` documented in `prisma/README.md`. Parameterized `Prisma.sql` in repository keeps Stage 2 offline checks passing before `prisma generate`. |
| **11** | Cursor pagination conventions | `pagination.ts`, `audit.repository.ts`, `team-alert.repository.ts` | `{ items, nextCursor }`, `limit` validated `1..100` (default `20`), `take = limit + 1`, base64url JSON cursor matching exact `ORDER BY` tuple + `id` tie-breaker; invalid cursor → `422 VALIDATION_FAILED ({ field: "cursor" })`. |
| **12** | Frontend expectations (`bodyHtml`, status history) | `MailReal-Desktop-Complete.html` (`0.6`, `8.1`, `8.11`, `11.13`) | Screen `0.6` shows active banner + 5 component rows; bounded `pastIncidents` (20) + `pastIncidentsNextCursor` + `GET /api/v1/status/incidents` prevents bloated initial payloads while supporting full history pagination. Screen `8.11` lists KB summaries; article detail returns `{ body, bodyHtml }` so frontend renders sanitized HTML safely while admin editor uses `body` + `bodyHtml`. |

---

## 3. Confirmed Requirements, Proposed Decisions & Remaining Questions

### 3.1 Decision Trace (All Confirmed User Decisions Incorporated)

| Decision ID | Confirmed Choice | Exact Impact on Design |
|---|---|---|
| **Q1** | **Option A:** Global `UNIQUE (slug)` | `kb_articles.slug` has `UNIQUE INDEX kb_articles_slug_uq (slug)`. Distinct slugs for `ar`/`en`. Duplicate slug → `409 KB_SLUG_TAKEN`. |
| **Q2** | **Option B:** `title_ar`, `title_en`, `body_ar`, `body_en` | `announcements` stores all 4 required non-empty columns (`CHECK` + Zod). `GET /api/v1/announcements/active` returns localized `title` and `body`. |
| **Q3** | **Option B:** Parameterized `LIKE` search (`?q=`) | `GET /api/v1/kb` accepts optional `?q=` (trimmed, 1..100 chars, whitespace-only rejected `422`), escapes `\`/`%`/`_`, filters `(title LIKE ? ESCAPE '\\' OR body LIKE ? ESCAPE '\\')` alongside `locale`, `product`, `published_at`, and cursor pagination. Zero `FULLTEXT`/ngram indexes. |
| **Q4** | **Split Staff Permissions** | Add `content.incidents.manage` (`super_admin` only), `content.announcements.manage` (`super_admin`, `support`), `content.kb.manage` (`super_admin`, `support`) to `STAFF_PERMISSIONS_MATRIX`; enforce via `requireStaffCan(...)`. |
| **Q5** | **Option B:** `marked` + `sanitize-html` | Add `marked` dependency (in Stage 2 only), configure securely, pipe rendered HTML through `sanitize-html` with strict KB allowlist; return both `body` (Markdown) and `bodyHtml` (sanitized HTML). |
| **Q6** | **Branch `feat/platform-content` from `origin/main` after Monitoring cleanup** | No worktree, no branch creation while Monitoring tree is dirty; wait for explicit clean-workspace confirmation + Stage 2 authorization. |
| **Timestamps** | `created_at` + `updated_at` on all 3 tables | Added to `status_incidents`, `announcements`, `kb_articles` (`DATETIME(3)`, UTC). |
| **Admin Paths** | `/admin/v1/content/*` | `/admin/v1/content/incidents`, `/admin/v1/content/announcements`, `/admin/v1/content/kb`. |
| **Multi-Incident Status** | Multiple open incidents allowed per component | No uniqueness constraint blocking concurrent incidents; component status = highest open severity (`critical > major > minor`), else `working`. |
| **Past Incidents Pagination** | **Option C:** Independent pagination | Bounded initial `pastIncidents` (20) + `pastIncidentsNextCursor` on `GET /api/v1/status`; separate `GET /api/v1/status/incidents?limit=&cursor=&component=`. |
| **Status Cache Invalidation** | Incident-only, post-commit | Clear `status:public:v1` **only** after committed incident create, status-relevant edit, or resolve. Never clear on announcements/KB or failed writes. |
| **Audience DI & Matching** | Injected `resolveAccountAudiences` at `api.ts`; `all` includes personal; single tenant only | Zero `platform → identity` import/query. Uses single `now` timestamp, `requireAuth` + `requireStatus("read-only")`. |
| **KB Publishing & Product Visibility** | Publish sets `published_at`; unpublish clears it; edit preserves published state; product-strict + `all` | Public endpoints enforce `published_at IS NOT NULL AND published_at <= now` and product visibility (`product = requested OR product = 'all'`). |
| **R1-D** | **Option D2:** Detail returns published `:slug` regardless of requested locale | `GET /api/v1/kb/:slug` returns the published, product-visible article for `:slug` regardless of `?locale=` / `Accept-Language` (e.g., `GET /api/v1/kb/dns-ar?locale=en` returns `dns-ar`). Never rejects on locale mismatch; never performs cross-slug translation lookup; no translation-group column added. Missing/unpublished/product-inaccessible → `404`. |
| **R1-L** | **Option L2:** List page-1 `ar → en` fallback with cursor-pinned locale | `GET /api/v1/kb`: on page 1 (no `cursor`), after applying `product` and `q` filters, if `locale=ar` has ≥ 1 matching published Arabic article → return Arabic only (`resolvedLocale: "ar"`, `fallbackApplied: false`; never mix `en`). If 0 Arabic matches → fall back to matching published English articles (`resolvedLocale: "en"`, `fallbackApplied: true`). Subsequent pages decode cursor-pinned `locale`, `fallbackApplied`, and normalized filter context (`product`, `q`) without re-evaluating fallback; tampered/mismatched cursors return `422 VALIDATION_FAILED`. |
| **Availability / 99.9% Boundary** | Explicitly out of scope | No uptime %, synthetic monitoring, or SLA calculations. |
| **Seeds & Rate Limits** | Zero seeded content rows; reuse `rateLimitByIp` (`public-status`, `public-kb`) | Empty tables work cleanly; no new rate-limiting system. |

### 3.2 Remaining Unresolved Questions
**None.** All plan ambiguities (Q1–Q6, R1-D, R1-L, and all additional design decisions) are resolved and confirmed by the user.

Only two operational gates remain before Stage 2 starts:
1. User confirmation that the Monitoring workspace (`feat/monitoring-alerts-infrastructure`) is finished and clean.
2. Separate explicit user authorization to begin Stage 2.

### 3.3 Exact R1-D (Option D2) & R1-L (Option L2) Behavioral Specification

#### A. `GET /api/v1/kb/:slug` (R1-D = Option D2)
1. Validate `:slug` (`^[a-z0-9]+(?:-[a-z0-9]+)*$`, length `2..160`) and optional query `{ locale?: "ar" | "en", product?: "workspace" | "send" | "personal" | "all" }` (`.strict()`).
2. Query `kb_articles` by `slug = :slug` with `published_at IS NOT NULL AND published_at <= now` and product visibility:
   - If `?product=workspace|send|personal`: `product IN (requested, 'all')`.
   - If `?product=all`: `product = 'all'`.
   - If `?product=` omitted: any product.
3. Do **not** filter by `locale`, do **not** reject when stored `locale` differs from `?locale=` or `Accept-Language`, and do **not** attempt any cross-slug lookup.
4. If no row matches → `404 NOT_FOUND` (indistinguishable across missing, unpublished, future-scheduled, or product-inaccessible articles).
5. If a row matches → return `{ id, slug, locale, title, body, bodyHtml, product, publishedAt }`.

#### B. `GET /api/v1/kb` (R1-L = Option L2 & Cursor Pinning)
1. Validate query `{ locale?: "ar" | "en", product?: "workspace" | "send" | "personal" | "all", q?: trimmed string 1..100, limit?: 1..100 (default 20), cursor?: string }` (`.strict()`). Resolve requested locale via `query.locale ?? req.locale` (default `"ar"`).
2. Compute canonical `filterHash = sha256(JSON.stringify({ product: product ?? null, q: q ?? null }))`.
3. **Page 1 (`cursor` omitted):**
   - If requested locale is `"ar"`:
     - Query published `ar` articles matching `product` visibility and optional parameterized `LIKE` `?q=` (`ORDER BY published_at DESC, id DESC LIMIT limit + 1`).
     - If ≥ 1 Arabic article matches → set `resolvedLocale = "ar"`, `fallbackApplied = false`. Do **not** mix English articles into the page.
     - If 0 Arabic articles match → query published `en` articles with the **exact same** `product`, `q`, and `published_at <= now` filters (`ORDER BY published_at DESC, id DESC LIMIT limit + 1`). Set `resolvedLocale = "en"`, `fallbackApplied = true`.
   - If requested locale is `"en"`:
     - Query published `en` articles only (no `en → ar` fallback). Set `resolvedLocale = "en"`, `fallbackApplied = false`.
4. **Cursor encoding (`nextCursor`):**
   - When `rows.length > limit`, slice to `limit` and encode `{ publishedAt: last.publishedAt.toISOString(), id: last.id, locale: resolvedLocale, fallbackApplied, filterHash }` as base64url JSON.
5. **Subsequent pages (`cursor` provided):**
   - Decode and validate cursor strictly (`publishedAt` valid ISO date, non-empty `id`, `locale` in `["ar", "en"]`, boolean `fallbackApplied`, and `filterHash` matching current normalized `(product, q)`).
   - Validate consistency against requested locale:
     - If `cursor.fallbackApplied === true`: `cursor.locale` MUST be `"en"` and requested locale MUST be `"ar"`.
     - If `cursor.fallbackApplied === false`: `cursor.locale` MUST equal requested locale.
     - Any malformed, invalid, or mismatched/tampered cursor → `422 VALIDATION_FAILED ({ field: "cursor" })`.
   - **Never re-evaluate the Arabic fallback condition** on cursor requests. Query strictly with `locale = cursor.locale`, the same `product` and `q` filters, `published_at IS NOT NULL AND published_at <= now`, and keyset predicate `(published_at < cursor.publishedAt OR (published_at = cursor.publishedAt AND id < cursor.id))`, ordered `published_at DESC, id DESC`.
   - Return `{ items, nextCursor, resolvedLocale: cursor.locale, fallbackApplied: cursor.fallbackApplied }`.

### 3.4 Proposed Technical Defaults (Confirmed Unless Adjusted)
1. **Open incident timing:** Open incidents affecting live status are `resolved_at IS NULL AND started_at <= now` (so a future-scheduled incident does not prematurely degrade status before `started_at`).
2. **Announcement early end:** `POST /admin/v1/content/announcements/:id/end` sets `ends_at = now` when `now >= starts_at`, or `ends_at = starts_at` when `starts_at > now` (making `[starts_at, ends_at)` empty while satisfying `CHECK (ends_at IS NULL OR ends_at >= starts_at)`). Already-ended rows (`ends_at !== null && ends_at <= now`) return `409 ANNOUNCEMENT_ALREADY_ENDED`.
3. **Incident status-relevant edit check:** On `PATCH /admin/v1/content/incidents/:id`, all editable fields (`title`, `component`, `severity`, `startedAt`) appear in the public status payload; cache is invalidated post-commit whenever at least one field actually changed compared to the locked `before` row.
4. **Announcements body format:** `body_ar` and `body_en` are stored as `TEXT` (plain text, max `10_000` chars each), localized via `req.locale`. Only `kb_articles.body` is Markdown rendered to `bodyHtml`.
5. **Parameterized raw SQL repository:** `content.repository.ts` uses parameterized `Prisma.sql` (`$queryRaw` / `$executeRaw`) while Prisma models/enums are fully defined in `prisma/schema/platform.prisma`, matching `team-alert.repository.ts` / `send-ip-pools` / `send-usage-overage` so Stage 2 offline `typecheck`/`build`/`test` pass without running `prisma generate`.

---

## 4. Existing Functionality & Components to Reuse

| Component | Path | Reuse Role |
|---|---|---|
| Customer auth & status | `src/core/auth/require-auth.ts`, `src/core/auth/require-status.ts` | `requireAuth`, `requireStatus("read-only")` on `GET /api/v1/announcements/active` |
| Staff auth & RBAC | `src/core/auth/staff-auth.ts`, `src/core/auth/permissions.ts` | `requireStaff` + `requireStaffCan("content.{incidents\|announcements\|kb}.manage")` |
| Locale middleware | `src/core/http/locale.ts` | `req.locale` (`"ar" \| "en"`, default `"ar"`) |
| IP rate limiter | `src/core/http/rate-limit.ts` | `rateLimitByIp` with `"public-status"` and `"public-kb"` prefixes |
| Zod validation | `src/core/http/validate.ts` | `validate({ params, query, body })` with `.strict()` schemas |
| Error framework | `src/core/errors/{app-error,error-codes,messages.en,messages.ar}.ts` | Bilingual `AppError` responses (`{ code, message, details }`) |
| HTML sanitizer lib | `sanitize-html` (`2.17.1`, already installed) | Server-side sanitization of `marked` HTML output (modeled on `src/core/security/html-sanitizer.ts`) |
| Redis client | `src/core/queue/connection.ts` | `redisConnection` with `status` check + `try/catch` fallback (matching `api-key-auth.ts`) |
| DB & tenant scope | `src/core/db/client.ts`, `src/core/db/tenant-scope.ts` | `db.$transaction`, `PLATFORM_GLOBAL_MODELS` |
| Identity public API (wired in `api.ts`) | `src/modules/identity/index.ts` | `getTenantKind`, `tenantRepository.findActiveProductCodes`, `recordAudit` |
| Existing `Locale` enum | `prisma/schema/identity.prisma` | Reused directly by `KbArticle.locale` |

---

## 5. Files / Modules to Create or Modify (Stage 2 Only)

### 5.1 Core, Schema & Composition Root
1. `package.json` & `package-lock.json` — Add `marked` (Stage 2 only, after confirming not already installed).
2. `prisma/schema/platform.prisma` — Add enums `StatusComponent`, `IncidentSeverity`, `AnnouncementAudience`, `KbProduct` and models `StatusIncident`, `Announcement`, `KbArticle` (with `createdAt`/`updatedAt`, `bodyAr`/`bodyEn` on `Announcement`, `slug @unique` + `body @db.MediumText` on `KbArticle`).
3. `prisma/migrations/<timestamp>_platform_content/migration.sql` — Hand-written MySQL 8.0.16+ DDL (`utf8mb4_0900_ai_ci`, `InnoDB`, enums, indexes, `UNIQUE`, `CHECK` constraints; no `FULLTEXT`). Prepared only, **not** applied in Stage 2.
4. `prisma/README.md` — Document new tables, indexes, and `CHECK` constraints.
5. `src/core/db/tenant-scope.ts` — Add `"StatusIncident"` and `"Announcement"` to `PLATFORM_GLOBAL_MODELS` (`"KbArticle"` already present).
6. `src/core/auth/permissions.ts` & `src/core/auth/permissions.test.ts` — Add `content.incidents.manage`, `content.announcements.manage`, `content.kb.manage` with confirmed `super_admin` / `support` mapping and full test coverage.
7. `src/core/errors/{error-codes,messages.en,messages.ar}.ts` — Add localized content error codes (`INCIDENT_NOT_FOUND`, `INCIDENT_ALREADY_RESOLVED`, `ANNOUNCEMENT_NOT_FOUND`, `ANNOUNCEMENT_ALREADY_ENDED`, `KB_ARTICLE_NOT_FOUND`, `KB_SLUG_TAKEN`, `KB_ARTICLE_ALREADY_PUBLISHED`, `KB_ARTICLE_NOT_PUBLISHED`).
8. `src/apps/api.ts` — Wire `resolveAccountAudiences` and `recordAudit` from `src/modules/identity/index.ts` and mount public/customer content routes on `customerRouter` (`/api/v1`) and admin content routes on `staffRouter` (`/admin/v1`).

### 5.2 Platform Content Module (`src/modules/platform/content/`)
1. `content.types.ts` — Domain enums/constants (`STATUS_COMPONENTS`, `SEVERITY_RANK`), record/DTO interfaces, DI dependency contracts (`AccountAudienceResolver`, `AuditRecorder`, `StatusCache`).
2. `markdown.ts` — `renderAndSanitizeMarkdown(markdown: string): string` using `marked` (secure config, no mangle/deprecated options, synchronous `marked.parse(..., { async: false, gfm: true, breaks: false })`) followed unconditionally by `sanitize-html` with strict KB allowlist.
3. `status-cache.ts` — Redis-backed cache (`status:public:v1`, 60s TTL) following `api-key-auth.ts` connection-status & error-fallback conventions, with test/in-memory fallback and `clearStatusCache()`.
4. `content.schemas.ts` — `.strict()` Zod schemas for all public, customer, and admin params/query/body payloads (including `?q=` trimmed `1..100` chars).
5. `content.repository.ts` — Parameterized `Prisma.sql` queries, `LIKE` wildcard escaping (`ESCAPE '\\'`), base64url keyset cursors, and transactional `SELECT ... FOR UPDATE` row-lock loaders for mutations.
6. `content.service.ts` — Business logic for public status & history pagination, active announcements, public KB list/detail, and transactional admin mutations with atomic `recordAudit` and post-commit incident-only status cache invalidation.
7. `content.controller.ts` — Thin Express handlers.
8. `content.routes.ts` — `createPublicContentRoutes`, `createCustomerContentRoutes`, `createAdminContentRoutes`.
9. `markdown.test.ts`, `content.service.test.ts`, `content.routes.test.ts` — Comprehensive offline Jest + Supertest suites.

---

## 6. Integrations & Dependencies

- **Acyclic Boundary (`npm run check:circular` = 0 cycles):**
  - `src/modules/platform/content/*` imports **only** `src/core/*`, `@prisma/client`, `express`, `zod`, `marked`, `sanitize-html`, and sibling files inside `content/`.
  - **Zero imports** from `src/modules/identity/*` (or any higher module) and **zero queries** on Identity tables (`tenants`, `tenant_products`, `users`, `audit_log`).
  - `src/apps/api.ts` injects both `resolveAccountAudiences` (using `getTenantKind` + `tenantRepository.findActiveProductCodes` strictly for the caller's single `ctx.actor.tenantId`) and `recordAudit` (from `src/modules/identity/index.ts`).
  - Content routers are mounted directly in `src/apps/api.ts` (not re-exported from `src/modules/platform/index.ts`).
- **Background Jobs / Workers:** None required (`N/A`).

---

## 7. Database & Prisma Schema Changes (Stage 2 Prepared Only)

### 7.1 Prisma Schema (`prisma/schema/platform.prisma`)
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
  bodyAr    String               @map("body_ar") @db.Text
  bodyEn    String               @map("body_en") @db.Text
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

### 7.2 Hand-Written Migration SQL Constraints (`CHECK`s, No `FULLTEXT`)
- `DEFAULT CHARACTER SET utf8mb4 COLLATE utf8mb4_0900_ai_ci ENGINE=InnoDB` on all 3 tables.
- **`status_incidents`:**
  - `CONSTRAINT status_incidents_title_non_empty_chk CHECK (CHAR_LENGTH(TRIM(title)) > 0)`
  - `CONSTRAINT status_incidents_resolved_after_started_chk CHECK (resolved_at IS NULL OR resolved_at >= started_at)`
- **`announcements`:**
  - `CONSTRAINT announcements_titles_non_empty_chk CHECK (CHAR_LENGTH(TRIM(title_ar)) > 0 AND CHAR_LENGTH(TRIM(title_en)) > 0)`
  - `CONSTRAINT announcements_bodies_non_empty_chk CHECK (CHAR_LENGTH(TRIM(body_ar)) > 0 AND CHAR_LENGTH(TRIM(body_en)) > 0)`
  - `CONSTRAINT announcements_window_chk CHECK (ends_at IS NULL OR ends_at >= starts_at)`
- **`kb_articles`:**
  - `UNIQUE INDEX kb_articles_slug_uq (slug)`
  - `CONSTRAINT kb_articles_slug_non_empty_chk CHECK (CHAR_LENGTH(TRIM(slug)) > 0)`
  - `CONSTRAINT kb_articles_title_non_empty_chk CHECK (CHAR_LENGTH(TRIM(title)) > 0)`
  - `CONSTRAINT kb_articles_body_non_empty_chk CHECK (CHAR_LENGTH(TRIM(body)) > 0)`
  - **No `FULLTEXT` index** (Confirmed Q3 = Option B).
- **Performance note for `?q=` (`LIKE`):** `WHERE locale = ? AND product IN (...) AND published_at IS NOT NULL AND published_at <= ? AND (title LIKE ? ESCAPE '\\' OR body LIKE ? ESCAPE '\\')` first narrows via `kb_articles_locale_product_published_idx` and scans matching published rows. For a curated KB (tens to a few hundred articles), this is sub-millisecond and avoids MySQL `ngram` token-length/stopword pitfalls; if KB size ever grows to tens of thousands of articles, a dedicated search index can be added later without changing the HTTP contract.

### 7.3 Prohibited Operations in Stage 1 & Stage 2
No `prisma migrate`, `prisma generate`, `db:seed`, `db push`, or live database operations will be executed until a separately approved Pre-PR Verification Gate.

---

## 8. API Endpoints & Validation Changes

### 8.1 Public & Customer Endpoints (`/api/v1`)

| Method | Full Mounted Path | Auth & Guards | Rate Limit | Query / Params (`.strict()`) | Response |
|---|---|---|---|---|---|
| `GET` | `/api/v1/status` | Public | `rateLimitByIp(60_000, 120, "public-status")` | `{ locale?: "ar" \| "en" }` | `200 { overallStatus, components: [{ component, status, openIncidentTitles }], openIncidents, pastIncidents, pastIncidentsNextCursor, generatedAt }` |
| `GET` | `/api/v1/status/incidents` | Public | `rateLimitByIp(60_000, 120, "public-status")` | `{ component?, limit?: 1..100, cursor?, locale? }` | `200 { items: ResolvedIncidentDto[], nextCursor }` (resolved incidents only, `started_at DESC, id DESC`) |
| `GET` | `/api/v1/announcements/active` | `requireAuth`, `requireStatus("read-only")` | — | `{ locale?: "ar" \| "en" }` | `200 { items: [{ id, title, body, audience, startsAt, endsAt }] }` |
| `GET` | `/api/v1/kb` | Public | `rateLimitByIp(60_000, 120, "public-kb")` | `{ locale?, product?, q? (trimmed 1..100), limit?: 1..100, cursor? }` | `200 { items: [{ id, slug, locale, title, product, publishedAt }], nextCursor, resolvedLocale, fallbackApplied }` (Option L2: page-1 `ar → en` fallback; cursor pins `locale`, `fallbackApplied`, and filter hash across subsequent pages) |
| `GET` | `/api/v1/kb/:slug` | Public | `rateLimitByIp(60_000, 120, "public-kb")` | `:slug` (`^[a-z0-9]+(?:-[a-z0-9]+)*$`, 2..160), `{ locale?, product? }` | `200 { id, slug, locale, title, body, bodyHtml, product, publishedAt }` (Option D2: returns published, product-visible `:slug` regardless of requested locale; no cross-slug lookup); `404` if missing/unpublished/wrong product |

### 8.2 Staff Admin Endpoints (`/admin/v1/content/*`)

| Method | Full Mounted Path | Staff Guards | Params / Query | Request Body (`.strict()`) | Success & Side Effects |
|---|---|---|---|---|---|
| `GET` | `/admin/v1/content/incidents` | `requireStaff`, `requireStaffCan("content.incidents.manage")` | `?component=&severity=&open=&limit=&cursor=` | None | `200 { items, nextCursor }` |
| `POST` | `/admin/v1/content/incidents` | `requireStaff`, `requireStaffCan("content.incidents.manage")` | None | `{ title, component, severity, startedAt? }` | `201` + atomic `audit_log` + post-commit clear status cache |
| `PATCH` | `/admin/v1/content/incidents/:id` | `requireStaff`, `requireStaffCan("content.incidents.manage")` | `:id` (UUID) | `{ title?, component?, severity?, startedAt? }` (≥1 field) | `200` + `FOR UPDATE` + atomic `audit_log` + post-commit clear status cache (if status-visible field changed) |
| `POST` | `/admin/v1/content/incidents/:id/resolve` | `requireStaff`, `requireStaffCan("content.incidents.manage")` | `:id` (UUID) | `{ resolvedAt? }` | `200` (`409` if resolved, `422` if `resolvedAt < startedAt`) + `FOR UPDATE` + atomic `audit_log` + post-commit clear status cache |
| `GET` | `/admin/v1/content/announcements` | `requireStaff`, `requireStaffCan("content.announcements.manage")` | `?audience=&active=&limit=&cursor=` | None | `200 { items, nextCursor }` |
| `POST` | `/admin/v1/content/announcements` | `requireStaff`, `requireStaffCan("content.announcements.manage")` | None | `{ titleAr, titleEn, bodyAr, bodyEn, audience, startsAt, endsAt? }` (`endsAt > startsAt`) | `201` + atomic `audit_log` (does **NOT** clear status cache) |
| `PATCH` | `/admin/v1/content/announcements/:id` | `requireStaff`, `requireStaffCan("content.announcements.manage")` | `:id` (UUID) | `{ titleAr?, titleEn?, bodyAr?, bodyEn?, audience?, startsAt?, endsAt? }` (≥1 field; effective `endsAt > startsAt`) | `200` + `FOR UPDATE` + atomic `audit_log` (does **NOT** clear status cache) |
| `POST` | `/admin/v1/content/announcements/:id/end` | `requireStaff`, `requireStaffCan("content.announcements.manage")` | `:id` (UUID) | `{}` | `200` (`409` if already ended) + `FOR UPDATE` + atomic `audit_log` (does **NOT** clear status cache) |
| `GET` | `/admin/v1/content/kb` | `requireStaff`, `requireStaffCan("content.kb.manage")` | `?locale=&product=&published=&q=&limit=&cursor=` | None | `200 { items, nextCursor }` (includes drafts) |
| `GET` | `/admin/v1/content/kb/:id` | `requireStaff`, `requireStaffCan("content.kb.manage")` | `:id` (UUID) | None | `200` full article (`body`, `bodyHtml`, draft or published) |
| `POST` | `/admin/v1/content/kb` | `requireStaff`, `requireStaffCan("content.kb.manage")` | None | `{ slug, locale, title, body, product, publishedAt? }` | `201` (`409 KB_SLUG_TAKEN` on duplicate) + atomic `audit_log` (does **NOT** clear status cache) |
| `PATCH` | `/admin/v1/content/kb/:id` | `requireStaff`, `requireStaffCan("content.kb.manage")` | `:id` (UUID) | `{ slug?, locale?, title?, body?, product? }` (≥1 field; preserves `publishedAt`) | `200` (`409 KB_SLUG_TAKEN` on duplicate) + `FOR UPDATE` + atomic `audit_log` (does **NOT** clear status cache) |
| `POST` | `/admin/v1/content/kb/:id/publish` | `requireStaff`, `requireStaffCan("content.kb.manage")` | `:id` (UUID) | `{ publishedAt? }` | `200` (`409` if already published with no new schedule) + `FOR UPDATE` + atomic `audit_log` (does **NOT** clear status cache) |
| `POST` | `/admin/v1/content/kb/:id/unpublish` | `requireStaff`, `requireStaffCan("content.kb.manage")` | `:id` (UUID) | `{}` | `200` (`409` if already unpublished) + `FOR UPDATE` + atomic `audit_log` (does **NOT** clear status cache) |

---

## 9. Authentication, Authorization, Security & Tenant Isolation

1. **Public Endpoints:** Unauthenticated, rate-limited (`public-status`, `public-kb`), zero customer/tenant/staff PII, unpublished drafts indistinguishable from non-existent slugs (`404`).
2. **HTML / XSS Defense (Confirmed Q5 = Option B):**
   - `marked.parse(markdown, { async: false, gfm: true, breaks: false })` converts Markdown to HTML; `marked` is **never** trusted as a sanitizer.
   - Output is always passed through `sanitize-html` with a strict allowlist:
     - `allowedTags`: `h1`, `h2`, `h3`, `h4`, `h5`, `h6`, `p`, `br`, `hr`, `blockquote`, `pre`, `code`, `ul`, `ol`, `li`, `strong`, `b`, `em`, `i`, `del`, `s`, `a`, `img`, `table`, `thead`, `tbody`, `tr`, `th`, `td`, `div`, `span`.
     - `allowedAttributes`: `a: ["href", "title", "rel"]`, `img: ["src", "alt", "title"]`, `p/div/span: ["dir"]`.
     - `allowedSchemes`: `["http", "https", "mailto"]`; `allowedSchemesByTag: { img: ["https"] }`; `allowProtocolRelative: false`; `disallowedTagsMode: "discard"`; `nonTextTags: ["script", "style", "textarea", "option", "noscript", "iframe", "object", "embed"]`; `transformTags.a` enforces `rel="noopener noreferrer"`.
     - Strips `<script>`, `<style>`, `<iframe>`, `on*` event attributes, inline `style`, `javascript:`, `vbscript:`, `data:` URLs, and non-`https` images.
3. **Customer Announcements:** `requireAuth` + `requireStatus("read-only")`. Audience derived solely from server-side `resolveAccountAudiences(ctx.actor.tenantId)` for the authenticated user's single current tenant — never client-supplied, never merging across tenants.
4. **Staff Admin Authorization:** Router-level `requireStaff` in `src/apps/api.ts` + per-route `[requireStaff, requireStaffCan(...)]` enforcing the split Q4 matrix (`super_admin` vs `support`; all other roles & customer tokens rejected with `403`).
5. **SQL Injection Defense:** 100% parameterized `Prisma.sql` queries + explicit escaping of `%`, `_`, `\` for `LIKE` patterns (`ESCAPE '\\'`).

---

## 10. Concurrency Risks, Invariants, Locking (`L1` → `L8`), Constraints & Retry Strategy

| Shared Resource / Invariant | Race Condition | Locking & DB Constraint Protection | Deadlock / Retry Policy |
|---|---|---|---|
| `kb_articles.slug` global uniqueness | Two staff create/rename articles to the same slug simultaneously | `UNIQUE INDEX kb_articles_slug_uq (slug)`; map MySQL `1062` / Prisma `P2002` → `409 KB_SLUG_TAKEN`. No meaningless row lock on `INSERT`. | No blind retry; deterministic `409`. |
| Incident edit / resolve (`resolved_at >= started_at`, no double-resolve, accurate `audit_log.before`) | Concurrent `PATCH` / `resolve` on same incident | `SELECT ... FROM status_incidents WHERE id = ? FOR UPDATE` inside `db.$transaction` covering read → validate → `UPDATE` → `recordAudit` through commit/rollback. Plus DB `CHECK (resolved_at IS NULL OR resolved_at >= started_at)`. | Single-row PK lock only; does not touch `L1..L8` tables (no deadlock cycle). |
| Announcement edit / end (`ends_at >= starts_at`, no double-end, accurate `audit_log.before`) | Concurrent `PATCH` / `end` on same announcement | `SELECT ... FROM announcements WHERE id = ? FOR UPDATE` inside `db.$transaction` through commit/rollback + DB `CHECK (ends_at IS NULL OR ends_at >= starts_at)`. | Single-row PK lock only; zero `L1..L8` interaction. |
| KB edit / publish / unpublish (preserve `published_at` on edit, accurate `audit_log.before`) | Concurrent `PATCH` / `publish` / `unpublish` on same article | `SELECT ... FROM kb_articles WHERE id = ? FOR UPDATE` inside `db.$transaction` through commit/rollback. | Single-row PK lock only; zero `L1..L8` interaction. |
| Status cache (`status:public:v1`) | Cache cleared before commit or on rollback | Cache invalidation executes **strictly post-commit** only after successful incident create, status-relevant edit, or resolve. Failed tx never invalidates cache. | Redis errors degrade gracefully to live DB read + `logger.warn`. |

---

## 11. Error Handling, Logging & Background-Job Behavior

- **Bilingual Error Codes (`error-codes.ts`, `messages.en.ts`, `messages.ar.ts`):**
  - `404`: `INCIDENT_NOT_FOUND`, `ANNOUNCEMENT_NOT_FOUND`, `KB_ARTICLE_NOT_FOUND` (public unpublished/missing KB slug returns `404`).
  - `409`: `INCIDENT_ALREADY_RESOLVED`, `ANNOUNCEMENT_ALREADY_ENDED`, `KB_SLUG_TAKEN`, `KB_ARTICLE_ALREADY_PUBLISHED`, `KB_ARTICLE_NOT_PUBLISHED`.
  - `422`: `VALIDATION_FAILED` (unknown fields via `.strict()`, invalid cursor, blank `?q=`, `resolvedAt < startedAt`, `endsAt <= startsAt`).
  - `401` / `403` / `429`: standard auth, RBAC, status, and IP rate-limit errors.
- **Logging:** Structured Pino warnings on Redis cache fallback only; never log secrets/tokens.
- **Background jobs:** `N/A`.

---

## 12. Automated Testing Strategy

### 12.1 Offline Stage 2 Jest & Verification Suites
1. **`src/modules/platform/content/markdown.test.ts`:** Normal GFM Markdown (headings, lists, tables, code blocks, links), Arabic RTL & English content, raw `<script>`/`<style>`/`<iframe>` stripping, `onerror`/`onclick` attribute stripping, `javascript:`/`vbscript:`/`data:` link & image blocking, `http:` image blocking vs `https:` image preservation, `rel="noopener noreferrer"` enforcement.
2. **`src/modules/platform/content/content.service.test.ts`:**
   - Empty tables behavior (all 5 components `working`, empty announcements, empty KB).
   - Component severity aggregation (`working`, single open incident, multiple open incidents `critical > major > minor`, resolve returns to `working`).
   - Public status caching & post-commit invalidation: invalidated on incident create/edit/resolve; **NOT** invalidated on failed incident mutations, announcements mutations, or KB mutations.
   - Independent history pagination (`GET /api/v1/status/incidents`) cursor consistency & `started_at DESC, id DESC` ordering.
   - Active announcements: single consistent `now`, time window boundaries (`starts_at <= now`, `ends_at IS NULL OR ends_at > now`), audience isolation (`all`, `workspace`, `send`, `personal`, personal tenant, multi-product tenant, viewer → `all` only), localized `title` + `body` (`ar` vs `en`).
   - Public KB: published-only filtering (drafts & future `published_at` excluded / `404`), product visibility (`product` + `all`; cross-product denied), parameterized `LIKE` `?q=` search (including wildcard escaping for `%`/`_`), **Option D2** detail route (`GET /api/v1/kb/dns-ar?locale=en` returns published Arabic article when product-visible; no cross-slug lookup), **Option L2** list page-1 `ar → en` fallback (`resolvedLocale: "en"`, `fallbackApplied: true` when 0 Arabic matches; Arabic-only without mixing English when ≥ 1 Arabic match; cursor pins resolved locale & filter hash on page 2+ even when `?locale=ar` is kept; tampered/filter-mismatched cursor → `422`), duplicate slug `P2002`/`1062` → `409 KB_SLUG_TAKEN`.
   - Admin mutations: `FOR UPDATE` locking on update/resolve/end/publish/unpublish (none on create), edit preserves `published_at`, atomic single `audit_log` row (`actor_staff_id`, `tenant_id = null`, `before`, `after`), rollback writes no audit row.
3. **`src/modules/platform/content/content.routes.test.ts` (Supertest):**
   - `GET /api/v1/status` & `GET /api/v1/status/incidents` without token (`200`) + IP rate limit (`429`).
   - `GET /api/v1/announcements/active`: no token → `401`, customer token → `200`, `Accept-Language: ar|en`.
   - `GET /api/v1/kb` & `GET /api/v1/kb/:slug`: no token → `200`, unpublished → `404`, `?q=` whitespace-only → `422`, `?limit=101` → `422`.
   - `/admin/v1/content/*`: no token → `401`; customer token → `403`; `support` staff → `403` on `/incidents*`, `200/201` on `/announcements*` and `/kb*`; `super_admin` → `200/201` on all three; `finance`/`deliverability`/`sales` → `403` on all three; unknown body keys → `422`.
4. **`src/core/auth/permissions.test.ts`:** Verify the 3 split content permissions across all 5 staff roles.
5. **Stage 2 Offline Commands:** `npx prisma validate`, `npm run check:circular` (`0` cycles), `npm run typecheck`, `npm run lint`, `npm run build`, Jest suites.

### 12.2 Deferred to Separate Pre-PR Verification Gate
- `prisma migrate deploy`, `prisma generate`, and real MySQL + Redis integration tests (testing `CHECK` constraints, `UNIQUE (slug)` race, `FOR UPDATE` concurrency, `LIKE` query execution, and real Redis cache invalidation).

---

## 13. Documentation Deliverables (Stage 2 Only)

1. `AGENT/features/platform-content/IMPLEMENTATION_REPORT.md` (including all 4 mandatory history sections).
2. `AGENT/PR/platform-content.md` (10-section PR template, no links to `IMPLEMENTATION_PLAN.md`).
3. `AGENT/features/platform-content/HANDOFF.md` (updated 12-section handoff).
4. `docs/postman/Mail-Real all team.postman.json` (targeted endpoint additions, JSON-validated, zero secrets).
5. `prisma/README.md` (new tables, constraints, indexes).
6. `AGENT/project-context/MODULE_DEPENDENCIES.md` & `API_ARCHITECTURE.md` (DI wiring and new endpoints).

---

## 14. Implementation Order & Dependencies (Only After Separate Stage 2 Authorization)

1. **Git Preparation (after user confirms Monitoring workspace is clean & authorizes Stage 2):**
   - Verify clean working tree (`git status --short --branch`).
   - Run `git fetch origin main`.
   - Run `git checkout -b feat/platform-content origin/main`.
   - Verify and report active branch (`feat/platform-content`), base commit hash (`origin/main`), and clean tree.
2. **Dependency & Schema Preparation:**
   - Install `marked` (`package.json` / `package-lock.json`).
   - Update `prisma/schema/platform.prisma`, prepare SQL migration (sorted after latest `origin/main` migration), update `prisma/README.md`.
   - Update `src/core/db/tenant-scope.ts`, `src/core/auth/permissions.ts` (+ `permissions.test.ts`), and `src/core/errors/{error-codes,messages.en,messages.ar}.ts`.
3. **Platform Content Implementation:**
   - Implement `content.types.ts`, `markdown.ts`, `status-cache.ts`, `content.schemas.ts`, `content.repository.ts`, `content.service.ts`, `content.controller.ts`, `content.routes.ts`.
   - Wire DI & mount routers in `src/apps/api.ts`.
4. **Tests & Offline Verification:**
   - Implement and run `markdown.test.ts`, `content.service.test.ts`, `content.routes.test.ts`, `permissions.test.ts`.
   - Run `npx prisma validate`, `npm run check:circular`, `npm run typecheck`, `npm run lint`, `npm run build`.
5. **Documentation & Stage 2 Hard Stop:**
   - Update Postman collection (JSON-validated), project-context docs, `IMPLEMENTATION_REPORT.md`, `AGENT/PR/platform-content.md`, and `HANDOFF.md`.
   - Stop before any Git commit/push or database/Prisma execution.

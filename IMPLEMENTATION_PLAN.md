# Implementation Plan — Send Email Templates, Send by Template & Suppressions

**Feature Folder:** `AGENT/features/send-templates-suppressions/`
**Stage:** Stage 1 — Discovery & Implementation Planning (**Awaiting Explicit User Approval**)
**Affected Modules / Paths:**
- `src/modules/send/templates/`
- `src/modules/send/suppressions/`
- `src/modules/send/emails/` (send by template + shared dashboard test-send pipeline)
- `src/modules/send/events/` (nullable `apiKeyId` + `templateVersionId` projection on logs)
- `src/modules/platform/notifications/template.renderer.ts` & `src/modules/platform/index.ts` (HTML-escaping option + variable extraction helper)
- `src/core/db/tenant-scope.ts` (`EmailTemplateVersion` in `PLATFORM_GLOBAL_MODELS`)
- `src/core/errors/` (localized bilingual error codes for templates & suppressions)
- `prisma/schema/send.prisma`, `prisma/schema/identity.prisma`, `prisma/migrations/<timestamp>_send_templates_and_suppression_checks/migration.sql`, `prisma/README.md`

---

## 1. Scope, Requirements & Acceptance Criteria

### 1.1 In Scope
1. **Database Schema & Migration (Prepared Only in Stage 2):**
   - Add `email_templates` and `email_template_versions` tables matching Schema Lessons & `Schema_Guides/Schema_send`:
     - `email_templates`: `id`, `tenant_id`, `name` (`UNIQUE (tenant_id, name)`), `current_version_id` (nullable FK → `email_template_versions`), `created_at`, `updated_at`.
     - `email_template_versions`: `id`, `template_id` (FK → `email_templates` `ON DELETE CASCADE`), `version_no` (`UNIQUE (template_id, version_no)`, `CHECK (version_no >= 1)`), `subject`, `html` (`MEDIUMTEXT`), `text` (nullable `TEXT`), `variables` (`JSON`), `created_by` (FK → `users`, nullability per Q1), `created_at`.
   - Alter `send_messages` (partitioned table, zero SQL FKs):
     - Append `template_version_id CHAR(36) NULL` (`ALGORITHM=INSTANT`).
     - Alter `api_key_id` to `CHAR(36) NULL` (per Q2, matching Schema Lessons so dashboard test-send shares the exact same `send_messages` pipeline without requiring an API key).
   - Verify and harden `suppressions` constraints & indexing:
     - Confirm existing `active_email` VIRTUAL generated column, `UNIQUE (tenant_id, active_email)`, `suppressions_no_remove_complaint_chk`, and `suppressions_removed_reason_chk` from `20261130120000_send_messages_events_suppressions_usage`.
     - Add `suppressions_removed_reason_non_empty_chk` (rejects blank/whitespace-only `removed_reason` even on direct SQL `UPDATE`, per Q6) and index `(tenant_id, created_at, id)` for filesort-free cursor pagination.
   - Document all hand-written CHECK constraints and index/DDL notes in `prisma/README.md`.
2. **Tenant Isolation Registry:**
   - Add `"EmailTemplateVersion"` to `PLATFORM_GLOBAL_MODELS` in `src/core/db/tenant-scope.ts` (has no `tenant_id`; always loaded through tenant-scoped `email_templates`).
3. **Template Rendering & HTML Escaping Reuse:**
   - Extend `renderTemplate` in `src/modules/platform/notifications/template.renderer.ts` (re-exported from `src/modules/platform/index.ts`) with an optional `{ escapeHtml?: boolean }` option (default `false` so all existing notification callers remain unchanged) plus `extractTemplateVars(text)` and `escapeHtml(value)`.
   - Refuse any `{{name}}` placeholder appearing in `subject`, `html`, or `text` that is not declared in `variables`.
   - HTML-escape variable values only inside `html` (`&`, `<`, `>`, `"`, `'`); leave `subject` and `text` unescaped, and validate rendered `subject` for length (`1..255`) and disallowed ASCII control characters (`\r`, `\n`, `\0`, etc.) to block header injection.
4. **Templates Management — Dashboard (`/api/v1/send/templates`) & Public API (`/v1/templates`):**
   - Dashboard (`owner`, `developer` per BRD §26):
     - `GET /api/v1/send/templates` — cursor-paginated list (`limit` 1..100, default 20, optional `name` filter).
     - `POST /api/v1/send/templates` — create template + immutable version 1 (`current_version_id = version1.id`).
     - `GET /api/v1/send/templates/:id` — read template with its versions.
     - `POST /api/v1/send/templates/:id/versions` — append immutable version `MAX(version_no) + 1` inside a locked transaction (does **not** change `current_version_id`).
     - `PATCH /api/v1/send/templates/:id` — set (or clear to `null`) `currentVersionId` (verified to belong to the same template) and/or rename `name`.
     - `DELETE /api/v1/send/templates/:id` — delete template and its versions (clearing `current_version_id = NULL` first inside the transaction; historical `send_messages.template_version_id` remains intact).
     - `POST /api/v1/send/templates/:id/preview` — render current or specified `versionId` with sample `variables` (no DB writes, no quota consumed).
     - `POST /api/v1/send/templates/:id/test-send` — send a test email through the exact same `EmailService` pipeline as `POST /v1/emails` so BR-19 (verified domain), BR-16 (trial verified recipients), active suppressions, daily quota, encrypted payload storage, and `send-delivery` worker all apply.
   - Public Send API (`/v1/templates`, `apiKeyAuth` + `apiKeyRateLimiter` + `requireScope("full")`, BRD §31):
     - Same CRUD + versions + preview surface (`GET /`, `POST /`, `GET /:id`, `POST /:id/versions`, `PATCH /:id`, `DELETE /:id`, `POST /:id/preview`).
5. **Send by Template (`POST /v1/emails` and `POST /v1/emails/batch`):**
   - Extend `sendEmailSchema` so callers send either raw content (`subject` + `html`/`text`) **or** a template (`template` by name or `templateId` by UUID, plus optional `variables`), mutually exclusive (per Q3).
   - Resolve template scoped strictly to `ctx.actor.tenantId` (foreign tenant → `404 TEMPLATE_NOT_FOUND`), require a non-null `current_version_id` (`422 TEMPLATE_NO_CURRENT_VERSION`), render `subject`/`html`/`text` with HTML-escaped values in `html`, and persist `send_messages.template_version_id`.
   - Support batched template resolution in `POST /v1/emails/batch` (no N+1 lookups).
6. **Suppressions Management — Dashboard (`/api/v1/send/suppressions`) & Public API (`/v1/suppressions`):**
   - Dashboard (`owner`, `developer` per BRD §26) and Public API (`/v1/suppressions`, `apiKeyAuth` + `apiKeyRateLimiter` + `requireScope("full")`, BRD §31):
     - `GET` — cursor-paginated list with filters `email`, `reason`, `active`.
     - `POST` — manually add one or more emails (`reason = 'manual'`, trimmed & lowercased, deduplicated; already-active addresses skipped without error or downgrade).
     - `DELETE /:id` — soft-remove with a required written `reason`, setting `removed_at`, `removed_by`, `removed_reason` and writing an `audit_log` entry via `auditService.record(tx, ctx, ...)` in the same transaction (BR-21).
     - Complaints (`reason = 'complaint'`) are unconditionally refused (API + DB CHECK) and stay unchanged (BR-18).
     - No endpoint or job ever deletes a `suppressions` row (§28); `source_message_id` may point to a message later pruned by `SendLogRetentionService`.
7. **Automated Tests & Documentation (Stage 2):**
   - Replace placeholder tests in `src/modules/send/templates/` and `src/modules/send/suppressions/` and expand `src/modules/send/emails/` and `src/modules/platform/notifications/` unit, route, and concurrency tests, plus real MySQL constraint/concurrency tests under `tests/integration/send/` (executed only in a separately approved Pre-PR Verification Gate).
   - Deliver `IMPLEMENTATION_REPORT.md`, `AGENT/PR/send-templates-suppressions.md`, API testing docs under `AGENT/api/testing/`, project-context updates, and Postman collection update in Stage 2.

### 1.2 Out of Scope
- Unsubscribe link handling / automatic `unsubscribe` suppression ingestion (separate Send feature; `unsubscribe` enum value is already supported in list/filters/removal).
- P13c shadow-row / superseded-manual reinstatement (not approved on 2026-12-01; see Q5).
- Executing migrations, `prisma generate`, seeding, or real MySQL/Redis integration tests during Stage 1 or Stage 2 (deferred to separately approved Pre-PR Verification Gate).

### 1.3 Acceptance Criteria
1. A developer creates a template (with version 1), saves new immutable versions (2, 3, ...), chooses the active `current_version_id`, previews it with sample values, and sends a test email through the full send pipeline.
2. `POST /v1/emails` (and batch) with a template renders and sends the template's current version, saves `send_messages.template_version_id`, never mutates old versions, refuses unknown variables, and HTML-escapes variable values inside `html`.
3. The suppression list shows every blocked address with its reason and filters (`email`, `reason`, `active`), and an active address is refused by `POST /v1/emails` (and sendable again after manual removal with a reason).
4. Developers add addresses by hand (trimmed/lowercased, already-active skipped) and remove non-complaint rows with a written reason; every removal is recorded in `audit_log` via `record()`.
5. A complaint cannot be removed via the dashboard, the public API, or a direct SQL `UPDATE` (enforced by MySQL `CHECK`).
6. Templates and suppressions work consistently through `/v1/templates` and `/v1/suppressions` with a `full`-scope API key, and cross-tenant IDs/names return `404`.

---

## 2. Review Findings & BRD / Schema Lesson References

### 2.1 Relevant Authoritative References
- **Mail Real BRD v1.8 (`AGENT/foundation/brd_extracted.txt`):**
  - `FR-API-08`: Templates with variables managed from the dashboard, with versions, preview, and test send without deploying code.
  - `FR-API-12`: Automatic suppression list (`hard_bounce`, `complaint`, `unsubscribe`) permanently blocking sends to the address for the tenant.
  - `FR-API-13`: Manual removal from suppression list with recorded reason; forbidden for complaints.
  - `BR-16`: Trial Send accounts can send only to verified recipients.
  - `BR-17`: Hard-bounced or complained addresses are never sent to again by the same account.
  - `BR-18`: Recipient complaints add the address to suppressions and cannot be manually removed.
  - `BR-19`: Sending is forbidden from domains not fully verified (SPF + DKIM).
  - `BR-21`: Security/permission/critical actions are recorded in `audit_log` with actor and timestamp.
  - `UC-06`: Send email via API, check key/limits/suppressions/content, queue for delivery, bounce adds suppression.
  - `§25`: Account status access levels (`trial`/`active`/`past_due` → `full`; `restricted` → `read-only` and sending stopped; `suspended`/`cancelled`/`deleted`/`blocked` → denied).
  - `§26`: Permission matrix — `مفاتيح API والقوالب والسجلات` (API keys, templates, logs, suppressions): **`owner` and `developer` only**.
  - `§28`: Retention — suppression list is **permanent for the life of the account**; message logs expire after 3–30 days by plan.
  - `§31`: Public Send API — `POST /v1/emails`, `POST /v1/emails/batch`, `CRUD /v1/templates`, `GET / POST / DELETE /v1/suppressions`.
  - `§32` & `MailReal-Desktop-Complete.html`: Screens `9.4 القوالب` (list: identifier/name, current subject, current version number, last modified), `9.5 محرر القالب` (subject, HTML editor, variable pills, save as version N+1, preview, test send), `9.9 قائمة الإيقاف` (add address, email, reason badge, since timestamp, remove action disabled for complaints).
- **Schema Lessons (`AGENT/foundation/schema_lessons.txt`, lines 4248–4489):**
  - `email_templates`: `id`, `tenant_id` (FK → `tenants`), `name` (`UNIQUE (tenant_id, name)`), `current_version_id` (nullable FK → `email_template_versions`).
  - `email_template_versions`: `id`, `template_id` (FK → `email_templates`), `version_no` (`>= 1`, `UNIQUE (template_id, version_no)`), `subject`, `html` (`MEDIUMTEXT` per `Schema_send`), `text` (optional), `variables` (`JSON`), `created_by` (FK → `users`). Immutable rows; every edit = new version.
  - `send_messages`: `api_key_id` (optional FK → `api_keys`), `template_version_id` (optional FK → `email_template_versions`; no SQL FK in MySQL due to monthly partitioning).
  - `suppressions`: `id`, `tenant_id`, `email`, `reason` (`hard_bounce | complaint | manual | unsubscribe`), `source_message_id` (nullable, no SQL FK to partitioned `send_messages`), `created_at`, `removed_at` (forbidden when `reason = 'complaint'`), `removed_by` (nullable FK → `users`), `removed_reason` (required when `removed_at` is set), `active_email` VIRTUAL generated column + `UNIQUE (tenant_id, active_email)`.
- **Backend Architecture (`AGENT/foundation/architecture.txt` & `AGENT/project-context/`):**
  - `§5`: Cross-module calls strictly via public `index.ts` (`platform/index.ts`, `identity/index.ts`, `domains/index.ts`); `0` circular dependencies (`npm run check:circular`).
  - `§11`: Tenant isolation (`forTenant` / explicit `tenant_id`, `PLATFORM_GLOBAL_MODELS` for child models without `tenant_id`, `404` on cross-tenant access).
  - `§12`: Hand-written CHECKs and generated columns documented in `prisma/README.md`.
  - `§15`: Cursor-paginated lists `{ items, nextCursor }` with `limit` default 20, max 100.

### 2.2 Critical Codebase Cross-Check Findings
1. **Empty Stubs Confirmed:** All files in `src/modules/send/templates/` and `src/modules/send/suppressions/` are empty; `template.service.test.ts` and `suppression.service.test.ts` contain only `test.todo(...)`. Neither router is mounted yet in `send.router.ts` or `public-api.router.ts`.
2. **`suppressions` Table & Core CHECKs Already Exist (from `send-emails`):**
   - `prisma/migrations/20261130120000_send_messages_events_suppressions_usage/migration.sql` ALREADY created `suppressions` with `active_email VIRTUAL`, `UNIQUE (tenant_id, active_email)`, `suppressions_no_remove_complaint_chk`, and `suppressions_removed_reason_chk` (`(removed_at IS NULL) = (removed_reason IS NULL)`), and documented them in `prisma/README.md` §19.
   - **Gap found:** `suppressions_removed_reason_chk` does NOT reject empty/whitespace-only strings (`''` or `'   '`), and `suppressions` lacks an index on `(tenant_id, created_at, id)` for cursor pagination.
   - **Retention safety verified:** `PrismaEventRepository.deleteExpiredBatch` deletes only `webhook_event_dispatches`, `send_events`, and `send_messages` — it NEVER touches `suppressions`, and `suppressions.source_message_id` has no SQL FK.
3. **`send_messages` Missing `template_version_id` AND `api_key_id` Is Currently `NOT NULL`:**
   - `send.prisma` (`SendMessage`) and `20261130120000` do **not** have `template_version_id` yet.
   - `send_messages.api_key_id` is currently `CHAR(36) NOT NULL`, conflicting with Schema Lessons (which marks `api_key_id` as optional) and blocking dashboard template test-send (`ctx.actor.kind === "user"`, no `apiKeyId`) from using the `EmailService` send pipeline directly.
   - `EmailService.sendEmail` (line 359), `EmailRepository`, and `LogService` (`event.service.ts` lines 714, 780, 838) currently assume `apiKeyId: string` is non-null.
4. **`renderTemplate` in `src/modules/platform/notifications/template.renderer.ts`:**
   - Uses `/\{\{\s*([\w.]+)\s*\}\}/g`, does not HTML-escape values, and is only called by `notification.service.ts` and `notification.jobs.ts` (all 2-arg calls). Extending with an optional 3rd parameter `options?: { escapeHtml?: boolean }` (default `false`) plus `extractTemplateVars` and `escapeHtml` is 100% backward-compatible.
5. **Response Envelope Convention Observation:**
   - Dashboard & newer Send routers (`webhooks`, `domains`, `logs`) return `{ data: ... }` (`200`/`201`/`202`) and `204` on hard delete (`webhook.controller.ts`, `send-domain.controller.ts`).
   - `emails` (`/v1/emails`) returns unwrapped JSON (`email.controller.ts`, `event.controller.ts#listPublicEmails`), whereas `/v1/webhooks` and `/v1/domains` share controllers with dashboard and return `{ data: ... }`.
   - Sharing controllers between `/api/v1/send/templates` & `/v1/templates`, and `/api/v1/send/suppressions` & `/v1/suppressions` (matching `webhook.controller.ts` and `send-domain.controller.ts`) keeps `{ data: ... }` consistent across both surfaces while leaving `/v1/emails` unwrapped (preserving backward compatibility).
6. **`auditService.record(tx, ctx, ...)` Compatibility Verified:**
   - `PrismaAuditRepository.record` natively supports BOTH `ctx.actor.kind === "user"` (`actorUserId`) and `ctx.actor.kind === "apiKey"` (`actorApiKeyId`), satisfying the DB `audit_log_exactly_one_actor_chk` CHECK constraint out of the box!
   - Import via `src/modules/identity/index.ts` (not `identity/audit/audit.service.ts` directly) to respect Architecture §5 (`madge --circular` remains 0).
7. **Working Tree Note:**
   - Local workspace is currently on `feat/send-webhooks` with an uncommitted modification in `docs/postman/Mail-Real all team.postman.json`. Must be preserved untouched during Stage 1 and handled safely before Stage 2 branch creation.

---

## 3. Confirmed Requirements, Proposed Decisions & Unresolved Questions

### 3.1 Confirmed Requirements (Fixed by Task, BRD, Schema Lessons & Codebase)
- `email_templates` (`UNIQUE (tenant_id, name)`, nullable `current_version_id`) and `email_template_versions` (`UNIQUE (template_id, version_no)`, `CHECK (version_no >= 1)`, `html MEDIUMTEXT`, immutable versions, `version_no = MAX + 1` in transaction).
- `EmailTemplateVersion` added to `PLATFORM_GLOBAL_MODELS` in `src/core/db/tenant-scope.ts`; versions always loaded through tenant-scoped `email_templates`.
- Saving a new version never modifies any existing version and never auto-replaces `current_version_id` until explicitly changed by the developer.
- Any `{{var}}` used in `subject`, `html`, or `text` not listed in `variables` is refused on create/save.
- Reuse `renderTemplate` from `src/modules/platform/index.ts` and HTML-escape values substituted into `html`.
- Dashboard endpoints under `/api/v1/send/templates` and `/api/v1/send/suppressions` allow only `owner` and `developer` roles (§26); public API endpoints under `/v1/templates` and `/v1/suppressions` require `apiKeyAuth` + `apiKeyRateLimiter` + `requireScope("full")` (§31).
- `POST /v1/emails` renders the current version of a tenant-owned template and persists `send_messages.template_version_id`; foreign-tenant templates return `404`; templates with `current_version_id = NULL` cannot be sent.
- Template test send executes through the same `EmailService` pipeline as `POST /v1/emails` (enforcing BR-19, BR-16, active suppressions, daily quota, payload store, and delivery queue).
- Manual suppression add trims/lowercases addresses, sets `reason = 'manual'`, and skips already-active addresses; removal requires a non-empty reason, populates `removed_at`/`removed_by`/`removed_reason`, writes an `audit_log` row with `record()` (BR-21), and unconditionally refuses `complaint` rows (BR-18, API + DB CHECK).
- `suppressions` rows are never deleted by any endpoint or retention job (§28); same email can be active in one tenant and unsuppressed in another; cross-tenant access returns `404`.

### 3.2 Unresolved Questions & Proposed Decisions Requiring User Confirmation

#### Q1 — `created_by` (templates) and `removed_by` (suppressions) for Public API (`/v1`) API-Key Requests *(explicitly requested by task)*
- **What is unclear:** Schema Lessons lists `email_template_versions.created_by` as a required FK → `users(id)` and `suppressions.removed_by` as an optional FK → `users(id)`. Public API requests under `/v1/templates` and `/v1/suppressions` authenticate with a `full`-scope API key (`ctx.actor.kind === "apiKey"`), which has no `userId`.
- **Why it matters:** Affects Prisma/MySQL column nullability on `email_template_versions.created_by` and audit/attribution semantics for API-key mutations.
- **Options:**
  - **Option A (Recommended):** Make `email_template_versions.created_by` nullable (`CHAR(36) NULL`, `ON DELETE SET NULL`), matching `suppressions.removed_by` (which is already `CHAR(36) NULL`, `ON DELETE SET NULL`). Set both to `ctx.actor.userId` for dashboard JWT users and `NULL` for API-key callers, while `audit_log` always records exact attribution (`actor_user_id` vs `actor_api_key_id`) inside the same transaction.
  - **Option B:** Keep `email_template_versions.created_by NOT NULL` and populate both `created_by` and `removed_by` with `api_keys.created_by` (the user who created the key) on `/v1` calls. *(Risk: misattributes automated/CI or teammate API-key mutations to the key creator, who may even be disabled.)*
  - **Option C:** Hybrid — keep `suppressions.removed_by = NULL` on API-key calls (consistent with existing system supersession rows) and fall back to `api_keys.created_by` only for `email_template_versions.created_by`.
- **Recommendation:** **Option A** — accurate attribution without misblaming key creators, consistent with `suppressions.removed_by` and `audit_log.actor_api_key_id`.

#### Q2 — Making `send_messages.api_key_id` Nullable for Dashboard Template Test Send
- **What is unclear:** Current `send_messages.api_key_id` is `CHAR(36) NOT NULL` in `20261130120000`, whereas Schema Lessons specifies `api_key_id` as optional. Dashboard test send (`POST /api/v1/send/templates/:id/test-send`) runs as a JWT `user` with no API key.
- **Why it matters:** Sharing the exact `EmailService` send pipeline requires either nullable `api_key_id` or forcing the dashboard user to own/pass an API key. Note that altering `api_key_id` to `NULL` on partitioned `send_messages` uses `ALGORITHM=COPY` (rebuilds partitions, same deployment note as `20261201120000` MVI).
- **Options:**
  - **Option A (Recommended):** Alter `send_messages.api_key_id` to `CHAR(36) NULL` (aligning with Schema Lessons), allow `EmailService` to execute dashboard test sends with `apiKeyId = null` (while `/v1/emails*` continues requiring `apiKeyAuth` and non-null `apiKeyId`), and update `LogItemDto` / `GetEmailResult` / CSV export to handle `apiKeyId: string | null`.
  - **Option B:** Keep `send_messages.api_key_id NOT NULL` and require dashboard test send to pass or auto-select an active API key of the tenant (fails when a tenant has no API key yet).
- **Recommendation:** **Option A** — matches Schema Lessons and Screen 9.5 UX (no API key prerequisite to test a template).

#### Q3 — `POST /v1/emails` (and `/batch`) Template Payload Contract
- **What is unclear:** Task states *"POST /v1/emails accepts a template and its values instead of subject, html and text"*. Desktop HTML docs show `"template": "order-shipped"` (name) alongside `"subject"`, and callers may also prefer identifying a template by UUID (`templateId`). Also `POST /v1/emails/batch` shares `sendEmailSchema`.
- **Why it matters:** Defines the public API contract for `/v1/emails` and `/v1/emails/batch`.
- **Options:**
  - **Option A (Recommended):** Strictly mutually exclusive raw vs template mode in `sendEmailSchema` (applied to both `POST /v1/emails` and `POST /v1/emails/batch`):
    - **Raw mode:** `subject` + (`html` and/or `text`); `template`, `templateId`, `variables` forbidden.
    - **Template mode:** either `template` (tenant-unique template `name`, e.g. `"order-shipped"`) **or** `templateId` (UUID), mutually exclusive, plus optional `variables?: Record<string, string | number | boolean>`; `subject`, `html`, `text` forbidden (`422 VALIDATION_FAILED`).
  - **Option B:** Template mode accepts `template` (name only, no `templateId`), plus optional `variables`; `subject`, `html`, `text` forbidden.
  - **Option C:** Allow an optional `subject` override alongside `template`.
- **Recommendation:** **Option A** — honors the task's *"instead of subject, html and text"*, supports both the documented `"template": "order-shipped"` name and UUID `templateId`, and seamlessly extends `/v1/emails/batch`.

#### Q4 — Runtime Variable Validation (Unknown Keys & Missing Variables at Send / Preview Time)
- **What is unclear:** Save-time rejection of undeclared `{{placeholders}}` in `subject`/`html`/`text` is confirmed. At **send** and **preview** time, two runtime behaviors must be confirmed:
  1. Caller passes an extra/unknown key in `variables` that is not in the version's declared `variables` list.
  2. Caller omits a variable that is actually used in the version's `subject`/`html`/`text`.
- **Why it matters:** Determines whether typos or incomplete variable maps fail fast with `422` or silently degrade to `""`.
- **Options:**
  - **Option A (Recommended):**
    - Unknown key in caller's `variables` → **refuse (`422 TEMPLATE_UNKNOWN_VARIABLE`)** on both send and preview.
    - Missing used variable at **send** time (`POST /v1/emails`, `/batch`, `test-send`) → **refuse (`422 TEMPLATE_MISSING_VARIABLES`)** so transactional emails never ship empty placeholders; at **preview** time, allow missing variables to render as `""` (so Screen 9.5 live preview works incrementally as the developer fills sample values).
  - **Option B:** Enforce unknown variables at save time only; at send/preview time ignore extra keys and render missing variables as `""` (default `renderTemplate` behavior).
- **Recommendation:** **Option A** — prevents silent broken transactional emails while keeping Screen 9.5 preview smooth.

#### Q5 — Suppression Removal Identifier, List Default `active` Filter & P13c Non-Reinstatement
- **What is unclear:**
  1. Should `DELETE /api/v1/send/suppressions/:id` and `DELETE /v1/suppressions/:id` identify the row by UUID `:id` with JSON body `{ "reason": "..." }` (matching every other Send resource and `DELETE /api/v1/mail/mailboxes/:id`)?
  2. When `?active` query param is omitted on `GET /suppressions`, should it return **all rows** (active + historical removed) or default to **active only (`active=true`)**?
  3. Per `KNOWN_LIMITATIONS_AND_RISKS.md` (line 85), P13c (reinstating a `manual` suppression that was previously superseded by a `hard_bounce` when the `hard_bounce` is later removed) was not approved on 2026-12-01 and flagged to revisit in FR-API-13.
- **Options:**
  - **Option A (Recommended):**
    1. Identify by UUID `:id` on both dashboard and `/v1/suppressions/:id`, with required JSON body `{ reason: string }` (`trim().min(1).max(1000)`).
    2. When `active` is omitted, return **all** rows for the tenant (`active=true` returns `removed_at IS NULL`; `active=false` returns `removed_at IS NOT NULL`).
    3. Keep the 2026-12-01 decision (**no P13c reinstatement**): explicitly removing the active suppression with a written reason makes the address sendable again.
  - **Option B:** Default `GET /suppressions` with omitted `active` to `active=true` (active rows only unless `active=false` or `active=all` is passed), and/or implement P13c reinstatement.
- **Recommendation:** **Option A** — consistent with all Send endpoints, unambiguous filter semantics, and intuitive operator removal behavior.

#### Q6 — Template `name` Validation Format & `suppressions_removed_reason_non_empty_chk` Hardening
- **What is unclear:**
  1. Should `email_templates.name` be restricted to slug-like identifiers (`^[a-z0-9][a-z0-9._-]{0,119}$`, trimmed & lowercased — matching Screen 9.4 `order-shipped`, `password-reset`, `invoice` and preventing case-collision confusion under `utf8mb4_0900_ai_ci`) or allow any trimmed non-empty string (`1..120` chars)?
  2. Should the migration add `suppressions_removed_reason_non_empty_chk` (`CHECK (removed_reason IS NULL OR CHAR_LENGTH(TRIM(removed_reason)) > 0)`) on top of existing `suppressions_removed_reason_chk`?
- **Recommendation:**
  1. Normalize `name` with `trim().toLowerCase()` and validate `^[a-z0-9][a-z0-9._-]{0,119}$` (`1..120` chars) so template names are clean API identifiers (`"template": "order-shipped"`).
  2. Add `suppressions_removed_reason_non_empty_chk` so empty/whitespace-only reasons are rejected at both Zod and MySQL levels.

---

## 4. Existing Functionality & Components to Reuse

| Component / Helper | Location | How Reused |
|---|---|---|
| `renderTemplate` | `src/modules/platform/index.ts` → `src/modules/platform/notifications/template.renderer.ts` | Extended with optional `{ escapeHtml?: boolean }` (default `false`), plus `extractTemplateVars` & `escapeHtml` exports; used for template preview, test-send, and `POST /v1/emails` rendering |
| `EmailService`, `EmailRepository`, `EmailPayloadStore` | `src/modules/send/emails/` | Reused for template-based `POST /v1/emails`, `POST /v1/emails/batch`, and dashboard `POST /api/v1/send/templates/:id/test-send` so all BR-19, BR-16, suppression, quota, idempotency, storage, and worker rules apply identically |
| `normalizeEmailAddress`, `hasDisallowedControlChars`, `emailStringSchema` | `src/modules/send/emails/email.schemas.ts` | Reused for suppression email normalization (`trim().toLowerCase()`), rendered subject header-injection checks, and test-send address validation |
| `auditService` / `recordAudit` | `src/modules/identity/index.ts` | Reused inside transactions for `send.suppression.remove` (mandatory BR-21), `send.suppression.add`, and template CRUD/version mutations |
| Auth & Status Guards | `src/core/auth/` (`requireAuth`, `apiKeyAuth`, `apiKeyRateLimiter`, `requireStatus`, `requireRole`, `requireScope`) | Reused in exact codebase guard order on all dashboard and `/v1` routes |
| `validate` middleware | `src/core/http/validate.js` | Reused for `.strict()` Zod body/query/params validation on every route |
| `withDeadlockRetry`, `isDeadlockOrWriteConflict`, `isRawDeadlockOrLockTimeout`, `isUniqueViolation` | `src/core/db/transaction-retry.ts` | Reused for concurrent version creation (`version_no = MAX + 1`) and suppression writes |
| `AppError` & bilingual error catalog | `src/core/errors/` (`app-error.ts`, `error-codes.ts`, `messages.en.ts`, `messages.ar.ts`) | Extended with template & suppression codes in both `en` and `ar` |
| `forTenant` / `PLATFORM_GLOBAL_MODELS` | `src/core/db/tenant-scope.ts` | Add `"EmailTemplateVersion"` to `PLATFORM_GLOBAL_MODELS` |
| Cursor encoding/decoding pattern | `src/modules/send/webhooks/webhook.schemas.ts` | Follow identical base64url `{ t, id }` keyset cursor pattern (`(created_at DESC, id DESC)`) |
| `suppressions` table & active-email lookup | `prisma/schema/send.prisma`, `email.repository.ts#findActiveSuppressedEmails`, `event.repository.ts` | Reused directly; no duplicate suppression table or duplicate send-time check |

---

## 5. Files / Modules to Create or Modify & Their Responsibilities

### 5.1 Modified Files
1. `prisma/schema/send.prisma` — Add `EmailTemplate` and `EmailTemplateVersion` models; add `templateVersionId String? @map("template_version_id") @db.Char(36)` and make `apiKeyId String?` on `SendMessage`; add `@@index([tenantId, createdAt, id])` on `Suppression`.
2. `prisma/schema/identity.prisma` — Add `emailTemplates EmailTemplate[]` relation on `Tenant` and `createdEmailTemplateVersions EmailTemplateVersion[] @relation("EmailTemplateVersionCreator")` on `User`.
3. `prisma/README.md` — Add new section documenting `email_templates`, `email_template_versions` (`CHECK (version_no >= 1)`), `send_messages` column alterations (`template_version_id`, nullable `api_key_id`), `suppressions_removed_reason_non_empty_chk`, and circular FK deletion handling.
4. `src/core/db/tenant-scope.ts` — Add `"EmailTemplateVersion"` to `PLATFORM_GLOBAL_MODELS` with explanatory comment.
5. `src/core/errors/error-codes.ts`, `src/core/errors/messages.en.ts`, `src/core/errors/messages.ar.ts` — Add localized codes:
   - `TEMPLATE_NOT_FOUND` (404)
   - `TEMPLATE_VERSION_NOT_FOUND` (404)
   - `TEMPLATE_NAME_EXISTS` (409)
   - `TEMPLATE_NO_CURRENT_VERSION` (422)
   - `TEMPLATE_UNKNOWN_VARIABLE` (422)
   - `TEMPLATE_MISSING_VARIABLES` (422)
   - `SUPPRESSION_NOT_FOUND` (404)
   - `SUPPRESSION_COMPLAINT_IMMUTABLE` (403)
   - `SUPPRESSION_ALREADY_REMOVED` (409)
6. `src/modules/platform/notifications/template.renderer.ts` & `src/modules/platform/index.ts` — Add `escapeHtml(value)`, `extractTemplateVars(text)`, and optional `options?: { escapeHtml?: boolean }` parameter on `renderTemplate` (default `false`); re-export from `platform/index.ts`.
7. `src/modules/send/emails/email.schemas.ts` — Extend `sendEmailSchema` to support mutually exclusive raw vs template mode (`template` / `templateId` + `variables`, per Q3); export reusable `emailStringSchema` and `templateVariablesValuesSchema`.
8. `src/modules/send/emails/email.repository.ts` — Add `templateVersionId: string | null` and `apiKeyId: string | null` to `SendMessageRecord`, `NewSendMessageRow`, `sendMessageSelect()`, `mapMessageRow()`, and `commitAcceptedMessages()` `INSERT INTO send_messages`.
9. `src/modules/send/emails/email.service.ts` — Inject optional `TemplateRendererDeps` / `TemplateRepository` (clean intra-module dependency, zero cycles); resolve & render templates for `sendEmail` and `sendBatch` (batched lookup); add `sendTemplateTestEmail(ctx, input)` sharing the exact same pre-check, quota, payload-store, DB-commit, and BullMQ enqueue pipeline with `apiKeyId = null` (per Q2); expose `templateVersionId` and `apiKeyId: string | null` in `GetEmailResult`.
10. `src/modules/send/events/event.service.ts` — Update `LogItemDto` (`apiKeyId: string | null`, `templateVersionId: string | null`), skip `findApiKeyName` when `message.apiKeyId === null`, and output `""` in CSV export when `apiKeyId` is `null`.
11. `src/modules/send/send.router.ts` — Mount `/templates` (`dashboardTemplateRoutes`) and `/suppressions` (`dashboardSuppressionRoutes`).
12. `src/modules/send/public-api.router.ts` — Mount `/templates` (`publicTemplateRoutes`) and `/suppressions` (`publicSuppressionRoutes`).
13. `src/modules/send/index.ts` — Export template and suppression services, repositories, schemas, and routers.

### 5.2 Filled / Created Files
1. `prisma/migrations/<timestamp>_send_templates_and_suppression_checks/migration.sql` — Additive migration SQL (prepared only in Stage 2; never executed until Pre-PR Gate).
2. `src/modules/send/templates/template.schemas.ts` — Strict Zod schemas for create, add-version, update (set current version / rename), list query + keyset cursor, preview, test-send, and params.
3. `src/modules/send/templates/template.repository.ts` — Parameterized SQL / Prisma data access with `SELECT ... FOR UPDATE` on `email_templates` for `MAX(version_no) + 1`, tenant-scoped reads/deletes, batch lookup by names/IDs for `POST /v1/emails/batch`.
4. `src/modules/send/templates/template.service.ts` — Business logic: variable declaration validation, HTML-escaped rendering via `renderTemplate`, immutable version creation with deadlock/unique retry, current-version switching, preview, test-send delegation to `EmailService`, and audit logging.
5. `src/modules/send/templates/template.controller.ts` — Thin Express handlers (`res.status(...).json({ data })` / `204`).
6. `src/modules/send/templates/template.routes.ts` — `dashboardTemplateRoutes` and `publicTemplateRoutes`.
7. `src/modules/send/suppressions/suppression.schemas.ts` — Strict Zod schemas for list filters (`email`, `reason`, `active`, `limit`, `cursor`) + keyset cursor, add (`{ email }` or `{ emails }`), remove (`{ reason }`), and `:id` param.
8. `src/modules/send/suppressions/suppression.repository.ts` — Tenant-scoped filtered cursor query, transactional manual add with `ER_DUP_ENTRY` skip handling on `suppressions_tenant_id_active_email_uq`, locked soft-removal returning before/after state.
9. `src/modules/send/suppressions/suppression.service.ts` — Business logic: normalization, manual add + audit, removal + BR-18 complaint guard + BR-21 `auditService.record(tx, ctx, ...)` in the same transaction.
10. `src/modules/send/suppressions/suppression.controller.ts` — Thin Express handlers.
11. `src/modules/send/suppressions/suppression.routes.ts` — `dashboardSuppressionRoutes` and `publicSuppressionRoutes`.
12. Tests:
    - `src/modules/platform/notifications/template.renderer.test.ts`
    - `src/modules/send/templates/template.service.test.ts` (replace placeholder)
    - `src/modules/send/templates/template.routes.test.ts`
    - `src/modules/send/suppressions/suppression.service.test.ts` (replace placeholder)
    - `src/modules/send/suppressions/suppression.routes.test.ts`
    - Updates to `src/modules/send/emails/email.schemas.test.ts`, `email.service.test.ts`, `email.routes.test.ts`, `email.repository.test.ts`, and `src/modules/send/events/event.service.test.ts`
    - Real MySQL integration suite: `tests/integration/send/templates-suppressions.integration.test.ts` (deferred to Pre-PR Gate execution).

---

## 6. Integrations & Dependencies

- **Cross-Module Boundaries (Architecture §5, 0 circular dependencies):**
  - `send` → `platform` (`renderTemplate`, `extractTemplateVars`, `escapeHtml` via `src/modules/platform/index.ts`).
  - `send` → `identity` (`auditService` via `src/modules/identity/index.ts`).
  - `send` → `domains` (`findDomainByNameForTenant` via `src/modules/domains/index.ts`, already used by `email.service.ts`).
- **Intra-Module Direction inside `src/modules/send/` (strictly acyclic):**
  - `template.schemas.ts` → `email.schemas.ts` (reuses `emailStringSchema`, `normalizeEmailAddress`, `hasDisallowedControlChars`).
  - `template.repository.ts` → `core/db/client.ts` (leaf repository).
  - `email.service.ts` → `template.repository.ts` + pure template render helper (e.g., `template.renderer-helper.ts` or exported pure functions from `template.schemas.ts` — **NOT** `template.service.ts`!) so `template.service.ts` → `email.service.ts` (for `test-send`) has **ZERO circular dependency**!
    - *Cycle-prevention note:* Keeping `renderAndValidateTemplateVersion(...)` in a small leaf module (`src/modules/send/templates/template.render.ts`) imported by both `template.service.ts` and `email.service.ts` guarantees a strict DAG:
      `template.service.ts` → `email.service.ts` → `template.repository.ts` + `template.render.ts` → `platform/index.ts`.
  - `suppression.*` has no dependency on `emails/` (only reuses `normalizeEmailAddress` / `emailStringSchema` from `email.schemas.ts` and `auditService` from `identity/index.ts`).

---

## 7. Database & Prisma Schema Changes

*(Prepared in Stage 2 only; **NOT applied** during Stage 1 or Stage 2. Applying requires a separately approved Pre-PR Verification Gate.)*

### 7.1 Prisma Models (`prisma/schema/send.prisma`)

```prisma
model EmailTemplate {
  id               String                 @id @default(uuid()) @db.Char(36)
  tenantId         String                 @map("tenant_id") @db.Char(36)
  name             String                 @db.VarChar(120)
  currentVersionId String?                @map("current_version_id") @db.Char(36)
  createdAt        DateTime               @default(now()) @map("created_at") @db.DateTime(3)
  updatedAt        DateTime               @updatedAt @map("updated_at") @db.DateTime(3)
  tenant           Tenant                 @relation(fields: [tenantId], references: [id], onDelete: Cascade)
  currentVersion   EmailTemplateVersion?  @relation("EmailTemplateCurrentVersion", fields: [currentVersionId], references: [id], onDelete: SetNull)
  versions         EmailTemplateVersion[] @relation("EmailTemplateVersions")

  @@unique([tenantId, name], map: "email_templates_tenant_id_name_uq")
  @@index([tenantId, createdAt, id], map: "email_templates_tenant_created_id_idx")
  @@index([currentVersionId], map: "email_templates_current_version_id_idx")
  @@map("email_templates")
}

/// Global child table without tenant_id (listed in PLATFORM_GLOBAL_MODELS in
/// src/core/db/tenant-scope.ts; always reached via tenant-scoped email_templates).
/// Hand-written CHECK in migration SQL: `email_template_versions_version_no_chk` (`version_no >= 1`).
model EmailTemplateVersion {
  id                 String          @id @default(uuid()) @db.Char(36)
  templateId         String          @map("template_id") @db.Char(36)
  versionNo          Int             @map("version_no")
  subject            String          @db.VarChar(500)
  html               String          @db.MediumText
  text               String?         @db.Text
  variables          Json
  createdBy          String?         @map("created_by") @db.Char(36) // Nullability per Q1
  createdAt          DateTime        @default(now()) @map("created_at") @db.DateTime(3)
  template           EmailTemplate   @relation("EmailTemplateVersions", fields: [templateId], references: [id], onDelete: Cascade)
  creator            User?           @relation("EmailTemplateVersionCreator", fields: [createdBy], references: [id], onDelete: SetNull)
  currentForTemplate EmailTemplate[] @relation("EmailTemplateCurrentVersion")

  @@unique([templateId, versionNo], map: "email_template_versions_template_id_version_no_uq")
  @@index([createdBy], map: "email_template_versions_created_by_idx")
  @@map("email_template_versions")
}
```

Changes to existing models in `prisma/schema/send.prisma`:
- **`SendMessage`:**
  - `apiKeyId String? @map("api_key_id") @db.Char(36)` (per Q2)
  - `templateVersionId String? @map("template_version_id") @db.Char(36)` (appended at end of table in SQL so `ADD COLUMN` uses `ALGORITHM=INSTANT`)
- **`Suppression`:**
  - Add `@@index([tenantId, createdAt, id], map: "suppressions_tenant_created_id_idx")`

### 7.2 Migration SQL Structure (`prisma/migrations/<timestamp>_send_templates_and_suppression_checks/migration.sql`)
- Explicit `DEFAULT CHARACTER SET utf8mb4 COLLATE utf8mb4_0900_ai_ci` on new tables.
- Create `email_templates` (first without the `current_version_id` FK), create `email_template_versions` with `CONSTRAINT email_template_versions_version_no_chk CHECK (version_no >= 1)`, then add all FKs:
  - `email_templates.tenant_id` → `tenants(id)` `ON DELETE CASCADE ON UPDATE CASCADE`
  - `email_template_versions.template_id` → `email_templates(id)` `ON DELETE CASCADE ON UPDATE CASCADE`
  - `email_template_versions.created_by` → `users(id)` `ON DELETE SET NULL ON UPDATE CASCADE` (or `RESTRICT` if Q1 Option B is chosen)
  - `email_templates.current_version_id` → `email_template_versions(id)` `ON DELETE SET NULL ON UPDATE CASCADE`
- Split `ALTER TABLE send_messages` cleanly:
  1. `ALTER TABLE send_messages ADD COLUMN template_version_id CHAR(36) NULL, ALGORITHM=INSTANT;`
  2. `ALTER TABLE send_messages MODIFY COLUMN api_key_id CHAR(36) NULL, ALGORITHM=COPY;` (if Q2 Option A approved; explicitly documented as table-copy DDL for maintenance window)
- `ALTER TABLE suppressions`:
  1. `ADD INDEX suppressions_tenant_created_id_idx (tenant_id, created_at, id), ALGORITHM=INPLACE, LOCK=NONE;`
  2. `ADD CONSTRAINT suppressions_removed_reason_non_empty_chk CHECK (removed_reason IS NULL OR CHAR_LENGTH(TRIM(removed_reason)) > 0);` (if Q6 approved)
- Preserve all existing generated columns (`suppressions.active_email`), existing CHECKs (`suppressions_no_remove_complaint_chk`, `suppressions_removed_reason_chk`), and `send_messages` monthly partitions and MVIs.

---

## 8. API Endpoints & Validation Changes

All schemas use Zod `.strict()` through `validate({ body, query, params })`. Cursor pagination follows `{ items, nextCursor }` with `limit` default `20`, max `100`, ordered `(created_at DESC, id DESC)`.

### 8.1 Templates Endpoints

| Method | Dashboard Path (`/api/v1/send/templates`) | Public Path (`/v1/templates`) | Status Guard | Role / Scope | Status | Purpose |
|---|---|---|---|---|---|---|
| `GET` | `/` | `/` | `read-only` | `owner`, `developer` / `full` | `200` | List templates (cursor + optional `name` filter) |
| `POST` | `/` | `/` | `full` | `owner`, `developer` / `full` | `201` | Create template with immutable version 1 (`current_version_id = v1.id`) |
| `GET` | `/:id` | `/:id` | `read-only` | `owner`, `developer` / `full` | `200` | Read template with all versions (`versionNo DESC`) |
| `POST` | `/:id/versions` | `/:id/versions` | `full` | `owner`, `developer` / `full` | `201` | Save new immutable version (`MAX + 1`; does **not** change `current_version_id`) |
| `PATCH` | `/:id` | `/:id` | `full` | `owner`, `developer` / `full` | `200` | Set/clear `currentVersionId` and/or rename `name` |
| `DELETE` | `/:id` | `/:id` | `full` | `owner`, `developer` / `full` | `204` | Delete template & its versions |
| `POST` | `/:id/preview` | `/:id/preview` | `read-only` | `owner`, `developer` / `full` | `200` | Render template (`currentVersionId` or specified `versionId`) with sample `variables` |
| `POST` | `/:id/test-send` | *(dashboard only)* | `full` | `owner`, `developer` | `202` | Send test email through full `EmailService` pipeline |

**Key Validation Rules (`template.schemas.ts`):**
- `name`: trimmed, lowercased, `1..120` chars matching `^[a-z0-9][a-z0-9._-]{0,119}$` (per Q6).
- `subject`: `1..500` chars (allows placeholders; **rendered** subject must be `1..255` chars with no ASCII control chars).
- `html`: `1..2_097_152` chars (fits `MEDIUMTEXT` and `EmailPayloadStore` 8 MiB encrypted cap).
- `text`: optional nullable string, up to `524_288` chars.
- `variables`: optional array (default `[]`) of up to `50` unique valid variable names (`^[a-zA-Z_][a-zA-Z0-9_.]*$`, max `64` chars, no trailing/consecutive dots).
- `variables` values map (preview, test-send, `POST /v1/emails`): `Record<string, string | number | boolean>`, max `50` entries, max value length `10_000` chars when stringified.
- `test-send` body: `{ from, to, cc?, bcc?, replyTo?, versionId?, variables?, tags? }` (`.strict()`, reusing `emailStringSchema`, `tagsSchema`, recipient caps).

### 8.2 Send Email by Template (`POST /v1/emails` & `POST /v1/emails/batch`)
- Existing raw payloads (`{ from, to, subject, html?, text?, ... }`) remain 100% backward-compatible.
- New template mode (mutually exclusive with `subject`/`html`/`text`, per Q3):
  ```json
  {
    "from": "orders@nile-trading.eg",
    "to": "client@example.com",
    "template": "order-shipped",
    "variables": { "name": "Mona", "order": "58213", "tracking_url": "https://track.example/58213" }
  }
  ```
  (Or `"templateId": "<uuid>"` instead of `"template"`.)
- Response (`202` single / `202|207` batch): unchanged `SentMessageResult` shape (with rendered `subject`); `GET /v1/emails/:id` and `GET /api/v1/send/logs*` include `templateVersionId: string | null` and `apiKeyId: string | null`.

### 8.3 Suppressions Endpoints

| Method | Dashboard Path (`/api/v1/send/suppressions`) | Public Path (`/v1/suppressions`) | Status Guard | Role / Scope | Status | Purpose |
|---|---|---|---|---|---|---|
| `GET` | `/` | `/` | `read-only` | `owner`, `developer` / `full` | `200` | List suppressions (`?email&reason&active&limit&cursor`) |
| `POST` | `/` | `/` | `full` | `owner`, `developer` / `full` | `201` | Add 1..100 emails manually (`{ email }` or `{ emails }`) |
| `DELETE` | `/:id` | `/:id` | `full` | `owner`, `developer` / `full` | `200` | Soft-remove suppression with `{ reason }` (`complaint` refused) |

**Key Validation Rules (`suppression.schemas.ts`):**
- `GET` query (`.strict()`): `email` (optional trimmed lowercased string, max 320, exact match on normalized email), `reason` (`hard_bounce | complaint | manual | unsubscribe`), `active` (`"true" | "false"` transformed to boolean), `limit` (`1..100`, default `20`), `cursor` (base64url `{ t, id }`).
- `POST` body (`.strict()`): union of `{ email: emailStringSchema }` or `{ emails: z.array(emailStringSchema).min(1).max(100) }`; normalized via `normalizeEmailAddress` (`trim().toLowerCase()`) and deduplicated before insert.
- `DELETE /:id`: params `{ id: uuid }` (`.strict()`); body `{ reason: z.string().trim().min(1).max(1000) }` (`.strict()`).

---

## 9. Authentication, Authorization, Security & Tenant Isolation

- **Guard Order (BRD §25 → §26 → validation):**
  - Dashboard (`/api/v1/send/templates*`, `/api/v1/send/suppressions*`): `requireAuth` → `requireStatus("read-only" | "full")` → `requireRole("owner", "developer")` → `validate(...)` → controller.
  - Public API (`/v1/templates*`, `/v1/suppressions*`): `apiKeyAuth` → `apiKeyRateLimiter()` → `requireStatus("read-only" | "full")` → `requireScope("full")` → `validate(...)` → controller.
  - `POST /v1/emails` & `POST /v1/emails/batch`: unchanged (`apiKeyAuth` → `apiKeyRateLimiter()` → `requireStatus("full")` → `requireScope("send_only", "full")` → `validate(...)`).
  - `send_only` API keys are rejected (`403 INSUFFICIENT_SCOPE`) on `/v1/templates*` and `/v1/suppressions*`, while they CAN send emails using an existing template via `POST /v1/emails` (read-only template lookup scoped to the key's `tenantId`).
- **Tenant Isolation:**
  - Every query uses `ctx.actor.tenantId` exclusively (never client-supplied tenant IDs).
  - `EmailTemplateVersion` is registered in `PLATFORM_GLOBAL_MODELS` (`src/core/db/tenant-scope.ts`) and NEVER queried directly by `versionId` without first verifying/joining the parent `email_templates.tenant_id = ctx.actor.tenantId`.
  - Cross-tenant template ID/name, template version ID, or suppression ID ALWAYS returns `404` (`TEMPLATE_NOT_FOUND`, `TEMPLATE_VERSION_NOT_FOUND`, `SUPPRESSION_NOT_FOUND`).
  - Same email address can be suppressed in Tenant A and unsuppressed in Tenant B (`UNIQUE (tenant_id, active_email)` is tenant-scoped).
- **XSS & Header Injection Prevention:**
  - Values rendered into `html` are strictly HTML-escaped (`&`, `<`, `>`, `"`, `'`) via `renderTemplate(version.html, values, { escapeHtml: true })`.
  - Rendered `subject` is validated with `hasDisallowedControlChars(renderedSubject)` and length `1..255` before sending or previewing, preventing SMTP header injection (`\r\n`).
- **Audit Logging (BR-21):**
  - Recorded inside the same MySQL transaction via `auditService.record(tx, ctx, ...)`:
    - `send.suppression.remove` (`targetType: "suppression"`, includes `email`, `reason`, `removedBy`, `removedReason`).
    - `send.suppression.add` (`targetType: "suppression"`, records count/emails added).
    - `send.template.create`, `send.template.version_create`, `send.template.update`, `send.template.delete` (never logging raw large HTML bodies in audit payloads — metadata only: `templateId`, `name`, `versionId`, `versionNo`, `currentVersionId`).
- **Log Redaction:** Never log email bodies, template variable values, or API keys in pino logs or errors.

---

## 10. Concurrency Risks, Invariants, Locking, Constraints & Retry Strategy

*(Note: Mail/domain `L1–L8` tables are not mutated by this feature; Send uses its own consistent lock hierarchy documented below.)*

| Shared Resource & Invariant | Possible Race Condition | Rows Locked (`SELECT ... FOR UPDATE`) | DB Constraints | Deadlock / Conflict & Retry Strategy |
|---|---|---|---|---|
| **Template version sequence (`email_template_versions.version_no = MAX + 1`, immutable)** | Two concurrent saves on the same template both read `MAX(version_no) = 1` and attempt to insert `version_no = 2` | `email_templates WHERE id = ? AND tenant_id = ? FOR UPDATE` inside the same transaction as `SELECT COALESCE(MAX(version_no), 0)` + `INSERT` | `UNIQUE (template_id, version_no)`, `CHECK (version_no >= 1)` | Serialized by parent `email_templates` row lock; wrapped in `withDeadlockRetry` (max 3 attempts) also retrying on `P2002` (`ER_DUP_ENTRY`) on `version_no` only; safe because no external side effects occur in TX |
| **Template name uniqueness (`(tenant_id, name)`)** | Concurrent creates or renames claiming the same name in a tenant | `UNIQUE` check + `email_templates FOR UPDATE` on rename | `UNIQUE (tenant_id, name)` | `P2002` / `ER_DUP_ENTRY` mapped to `409 TEMPLATE_NAME_EXISTS` (never retried) |
| **Template current-version switch vs delete (`email_templates.current_version_id`)** | Concurrent `PATCH` setting `current_version_id` while `DELETE` removes the template | Both lock `email_templates WHERE id = ? AND tenant_id = ? FOR UPDATE` first; `DELETE` sets `current_version_id = NULL` then deletes row | FK `current_version_id → email_template_versions(id) ON DELETE SET NULL`, FK `template_id → email_templates(id) ON DELETE CASCADE` | Loser sees 0 rows (`404 TEMPLATE_NOT_FOUND`) cleanly |
| **Active suppression uniqueness (`(tenant_id, active_email)`) on manual add** | Concurrent `POST /suppressions` or concurrent delivery-result hard-bounce/complaint inserting the same active email | Query active rows in TX; insert each missing email in ascending normalized email order (consistent lock ordering) | `active_email VIRTUAL`, `UNIQUE (tenant_id, active_email)` | Per-email `ER_DUP_ENTRY` (1062) on `suppressions_tenant_id_active_email_uq` caught and classified as `skipped` (idempotent, never downgrades an active `hard_bounce`/`complaint`); deadlock/lock-timeout retried via `withDeadlockRetry` |
| **Suppression removal & complaint immutability (BR-18, BR-21)** | Concurrent `DELETE /suppressions/:id` (double removal) or concurrent `DeliveryResultService` upgrading `manual → complaint` while user removes `manual` | `SELECT ... FROM suppressions WHERE id = ? AND tenant_id = ? FOR UPDATE` inside TX covering validation + `UPDATE` + `audit_log` insert | `suppressions_no_remove_complaint_chk`, `suppressions_removed_reason_chk`, `suppressions_removed_reason_non_empty_chk` | Second concurrent removal sees `removed_at IS NOT NULL` → `409 SUPPRESSION_ALREADY_REMOVED` (preserves original `removed_at`/`removed_by`/`removed_reason`). Concurrent complaint supersession marks old row removed with `system:v1:superseded_by:<newId>`, so user removal sees `409` while the new complaint row stays active and unremovable |
| **Template send & test-send quota / idempotency** | Simultaneous sends against daily quota or duplicate `Idempotency-Key` | Reuses existing `EmailService` lock order (`send_idempotency` → `send_messages` → `send_usage_daily` → `send_quota_refunds FOR SHARE`) | `send_idempotency` UNIQUE, `send_usage_daily` guard | Existing `EmailService` & `TierService` Lua/DB guarantees preserved untouched |

---

## 11. Error Handling, Logging & Background-Job Behavior

- **Error Handling:** All failures throw `AppError` with bilingual `en`/`ar` messages (`{ code, message, details }`):
  - `404 TEMPLATE_NOT_FOUND`, `404 TEMPLATE_VERSION_NOT_FOUND`, `404 SUPPRESSION_NOT_FOUND`
  - `409 TEMPLATE_NAME_EXISTS`, `409 SUPPRESSION_ALREADY_REMOVED`
  - `403 SUPPRESSION_COMPLAINT_IMMUTABLE` (BR-18), `403 SEND_DOMAIN_NOT_VERIFIED` (BR-19), `403 UNVERIFIED_RECIPIENT_TRIAL` (BR-16), `403 INSUFFICIENT_ROLE`, `403 INSUFFICIENT_SCOPE`
  - `422 VALIDATION_FAILED`, `422 TEMPLATE_NO_CURRENT_VERSION`, `422 TEMPLATE_UNKNOWN_VARIABLE`, `422 TEMPLATE_MISSING_VARIABLES`, `422 RECIPIENT_SUPPRESSED`
  - `429 DAILY_LIMIT_EXCEEDED`, `429 RATE_LIMIT_EXCEEDED`
- **Logging:** Structured `pino` logs for template/suppression errors and operational warnings without logging rendered HTML, template bodies, variable values, or API keys.
- **Background Jobs:**
  - No new BullMQ queues or repeatable schedules are needed.
  - Template sends and dashboard test sends enqueue on the existing `QUEUE_NAMES.SEND_DELIVERY` (`deliver-email`) queue using rendered `subject`, `html`, `text` stored in `EmailPayloadStore` (so worker delivery is completely insulated from future template edits or template deletion!).
  - `SendLogRetentionService` continues deleting only expired `send_messages` / `send_events` / webhook dispatches and **never** deletes `suppressions` rows (§28).

---

## 12. Automated Testing Strategy

### 12.1 Stage 2 Permitted Offline Checks & Mocked Jest Suites
- `npx prisma validate`
- `npm run check:circular` (must report `0` cycles)
- `npm run lint`
- `npm run typecheck` (noting any pre-existing unrelated Prisma-client errors if `prisma generate` has not been run yet)
- `npm test` (unit + route tests with mocked Prisma/Redis):
  1. **`template.renderer.test.ts`**: default unescaped behavior preserved for notifications; `{ escapeHtml: true }` escapes `& < > " '`; `extractTemplateVars` extracts unique placeholders cleanly.
  2. **`template.service.test.ts` & `template.routes.test.ts`**:
     - Create template with version 1 (`currentVersionId = v1.id`), duplicate name → `409`.
     - Add version 2 does **not** replace `currentVersionId` until `PATCH` explicitly changes it; version 1 remains immutable.
     - Two concurrent version saves → serialized to versions 2 and 3 (both succeed, no overwrite, retry on `P2002` verified).
     - Undeclared `{{var}}` in `subject`, `html`, or `text` → refused (`422 TEMPLATE_UNKNOWN_VARIABLE`).
     - HTML in variable value (`<script>alert(1)</script>`, `" onclick="..."`, `A & B`) is escaped in `html` and unescaped in `subject`/`text`; CRLF in rendered `subject` → refused (`422`).
     - Preview renders current or explicit `versionId` without side effects; no current version → refused.
     - Test send delegates through `EmailService` pipeline (enforcing BR-19 unverified domain, BR-16 trial recipients, active suppressions, daily quota, and saving `template_version_id`).
     - Delete clears `current_version_id` and removes template; foreign-tenant template/version → `404`.
     - RBAC (`owner`/`developer` allowed; `admin`/`billing`/`member` → `403`), account status (`restricted` read-only allowed on GET/preview, blocked on writes/test-send), and `/v1/templates` (`full` key allowed, `send_only` → `403`).
  3. **`email.schemas.test.ts`, `email.service.test.ts`, `email.routes.test.ts`, `email.repository.test.ts`**:
     - `POST /v1/emails` with `template` / `templateId` + `variables` renders current version, HTML-escapes `html`, saves `send_messages.template_version_id`, and rejects mixing `template` with `subject`/`html`/`text`.
     - Foreign-tenant template → `404`; template with `current_version_id = null` → `422 TEMPLATE_NO_CURRENT_VERSION`; unknown/missing variable → `422`.
     - `POST /v1/emails/batch` with mixed raw and template items resolves templates in batch and reports per-item rejections cleanly.
     - Active suppression blocks `POST /v1/emails` (`422 RECIPIENT_SUPPRESSED`); after removal with a reason, `POST /v1/emails` succeeds.
  4. **`suppression.service.test.ts` & `suppression.routes.test.ts`**:
     - List with `email`, `reason`, `active` filters and cursor pagination (`limit` cap 100).
     - Manual add (single and batch): trimmed & lowercased, `reason = 'manual'`, already-active addresses skipped (including concurrent `ER_DUP_ENTRY`), audit recorded.
     - Removal with written reason sets `removed_at`, `removed_by` (`userId` on dashboard, `null` on API key per Q1), `removed_reason`, and calls `auditService.record(tx, ctx, ...)` (BR-21); missing/blank reason → `422`; already removed → `409`.
     - Complaint removal → refused (`403 SUPPRESSION_COMPLAINT_IMMUTABLE`) and row stays unchanged (BR-18).
     - Cross-tenant suppression ID → `404`; tenant A active suppression does not block tenant B.
     - RBAC (`owner`/`developer` only) and `/v1/suppressions` (`full` API key only; `send_only` → `403`).

### 12.2 Deferred Real MySQL / Redis Integration Suite (Pre-PR Verification Gate Only)
- `tests/integration/send/templates-suppressions.integration.test.ts` (authored in Stage 2, **NOT executed** until a separately approved Pre-PR Verification Gate runs `prisma migrate deploy` + `prisma generate`):
  - Verifies MySQL `CHECK` enforcement (`email_template_versions_version_no_chk`, `suppressions_no_remove_complaint_chk`, `suppressions_removed_reason_chk`, `suppressions_removed_reason_non_empty_chk`) via negative direct SQL `INSERT`/`UPDATE` statements (including direct `UPDATE suppressions SET removed_at = UTC_TIMESTAMP(3), removed_reason = 'hack' WHERE reason = 'complaint'` failing at InnoDB!).
  - Verifies real concurrent InnoDB transactions saving two template versions simultaneously produce versions 2 and 3.
  - Verifies `active_email` VIRTUAL generated column allows re-insertion of a new active row (e.g., new `hard_bounce`) after manual removal while preserving the historical removed row forever.
  - Verifies `send_messages.template_version_id` and nullable `api_key_id` on partitioned `send_messages`.

---

## 13. Documentation Deliverables (Stage 2)

1. `AGENT/features/send-templates-suppressions/IMPLEMENTATION_REPORT.md` — Complete report including all 4 mandatory history sections (Questions & Answers, Problems Encountered & Resolutions, Decisions & Changes History, All Changes & Modifications History).
2. `AGENT/PR/send-templates-suppressions.md` — Standardized 10-section PR description (no links to `IMPLEMENTATION_PLAN.md`).
3. `AGENT/api/testing/send-templates-suppressions-api.md` (and updates to `AGENT/api/testing/send-emails-api.md` for template send fields) — Exact HTTP contracts, headers, Zod rules, real response examples, and bilingual error codes.
4. `AGENT/project-context/` updates (`API_ARCHITECTURE.md`, `DATABASE_ARCHITECTURE.md`, `MODULE_DEPENDENCIES.md`, `KNOWN_LIMITATIONS_AND_RISKS.md`).
5. `docs/postman/Mail-Real all team.postman.json` — Targeted, JSON-validated additions for `/api/v1/send/templates*`, `/v1/templates*`, `/api/v1/send/suppressions*`, `/v1/suppressions*`, and template-send examples under `/v1/emails` (preserving all existing team folders/changes).

---

## 14. Implementation Order & Dependencies

*(Begins only after explicit Stage 1 approval and creation of the user-provided feature branch from fetched `origin/main`.)*

1. **Schema & Migration Sources (Prepared Only):** Update `prisma/schema/send.prisma`, `prisma/schema/identity.prisma`, `prisma/migrations/<timestamp>_send_templates_and_suppression_checks/migration.sql`, `prisma/README.md`, and `src/core/db/tenant-scope.ts`; run `npx prisma validate`.
2. **Shared Infrastructure:** Add bilingual error codes in `src/core/errors/`; extend `src/modules/platform/notifications/template.renderer.ts` + `src/modules/platform/index.ts` + `template.renderer.test.ts`.
3. **Templates Slice:** Implement `template.render.ts`, `template.schemas.ts`, `template.repository.ts`.
4. **Emails & Logs Integration:** Update `email.schemas.ts`, `email.repository.ts`, `email.service.ts` (template send + batch template resolution + shared `sendTemplateTestEmail`), and `event.service.ts` (nullable `apiKeyId` + `templateVersionId`).
5. **Templates Service / Controller / Routes:** Implement `template.service.ts`, `template.controller.ts`, `template.routes.ts`.
6. **Suppressions Slice:** Implement `suppression.schemas.ts`, `suppression.repository.ts`, `suppression.service.ts`, `suppression.controller.ts`, `suppression.routes.ts`.
7. **Router & Module Exports:** Wire `send.router.ts`, `public-api.router.ts`, and `src/modules/send/index.ts`.
8. **Automated Tests:** Author/update all unit, route, concurrency, and real-DB integration test files; run `npx prisma validate`, `npm run check:circular`, `npm run lint`, `npm run typecheck`, and mocked Jest suites.
9. **Documentation & Postman:** Write `IMPLEMENTATION_REPORT.md`, `AGENT/PR/send-templates-suppressions.md`, API docs, project-context updates, and validate `docs/postman/Mail-Real all team.postman.json`; stop before any DB operations or Git commit/push.

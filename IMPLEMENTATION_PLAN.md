# Implementation Plan — Send Email Templates, Send by Template & Suppressions

**Feature Folder:** `AGENT/features/send-templates-suppressions/`
**Plan Revision:** Rev. 2 — All Decisions (`Q1`–`Q6`) & Additional Confirmations Locked
**Stage:** Stage 1 — Discovery & Implementation Planning (**Awaiting Final Explicit Stage 2 Approval**)
**Prepared Feature Branch:** `feat/send-templates-suppressions` (branched from `origin/main` @ `b6454d3d4d3864eb2796a298caef5fa4561986df`)
**Affected Modules / Paths:**
- `src/modules/send/templates/`
- `src/modules/send/suppressions/`
- `src/modules/send/emails/` (send by template + shared dashboard test-send pipeline)
- `src/modules/send/events/` (nullable `apiKeyId` + `templateVersionId` projection on logs & CSV export)
- `src/modules/platform/notifications/template.renderer.ts` & `src/modules/platform/index.ts` (HTML-escaping option + variable extraction helper)
- `src/core/db/tenant-scope.ts` (`EmailTemplateVersion` in `PLATFORM_GLOBAL_MODELS`)
- `src/core/errors/` (localized bilingual error codes for templates & suppressions)
- `prisma/schema/send.prisma`, `prisma/schema/identity.prisma`, `prisma/migrations/<timestamp>_send_templates_and_suppression_checks/migration.sql`, `prisma/README.md`

---

## 1. Scope, Requirements & Acceptance Criteria

### 1.1 In Scope
1. **Database Schema & Migration (Prepared Only in Stage 2 — Never Executed Until Separately Approved Pre-PR Verification Gate):**
   - Add `email_templates` and `email_template_versions` tables matching Schema Lessons & `Schema_Guides/Schema_send`:
     - `email_templates`: `id`, `tenant_id` (`ON DELETE CASCADE`), `name` (`VARCHAR(120)`, normalized slug, `UNIQUE (tenant_id, name)`), `current_version_id` (nullable FK → `email_template_versions` `ON DELETE SET NULL`), `created_at`, `updated_at`.
     - `email_template_versions`: `id`, `template_id` (FK → `email_templates` `ON DELETE CASCADE`), `version_no` (`INT`, `UNIQUE (template_id, version_no)`, `CHECK (version_no >= 1)`), `subject` (`VARCHAR(500)`), `html` (`MEDIUMTEXT`), `text` (nullable `TEXT`), `variables` (`JSON`), `created_by` (`CHAR(36) NULL`, FK → `users` `ON DELETE SET NULL`, per confirmed **Q1 Option A**), `created_at`.
   - Alter `send_messages` (monthly partitioned table, **zero SQL foreign keys**):
     - Append `template_version_id CHAR(36) NULL` (`ALGORITHM=INSTANT`). No SQL FK to `email_template_versions`.
     - Alter `api_key_id` from `NOT NULL` to `CHAR(36) NULL` (`ALGORITHM=COPY`, per confirmed **Q2 Option A** and Schema Lessons).
   - Harden & index `suppressions` (preserving existing `active_email` VIRTUAL generated column, `UNIQUE (tenant_id, active_email)`, `suppressions_no_remove_complaint_chk`, and `suppressions_removed_reason_chk` from `20261130120000_send_messages_events_suppressions_usage`):
     - Add `suppressions_removed_reason_non_empty_chk` (`CHECK (removed_reason IS NULL OR CHAR_LENGTH(TRIM(removed_reason)) > 0)`, per confirmed **Q6.2 Option A**).
     - Add secondary index `suppressions_tenant_created_id_idx (tenant_id, created_at, id)` (`ALGORITHM=INPLACE, LOCK=NONE`) for filesort-free cursor pagination.
   - Document all hand-written CHECK constraints, circular-FK deletion handling, and partitioned-table DDL implications in `prisma/README.md`.
2. **Tenant Isolation Registry:**
   - Add `"EmailTemplateVersion"` to `PLATFORM_GLOBAL_MODELS` in `src/core/db/tenant-scope.ts` (child model without `tenant_id`; always reached through tenant-scoped `email_templates`).
3. **Template Rendering & HTML Escaping Reuse:**
   - Extend `renderTemplate` in `src/modules/platform/notifications/template.renderer.ts` (re-exported via `src/modules/platform/index.ts`) with an optional 3rd parameter `options?: { escapeHtml?: boolean }` (default `false` so all existing notification callers remain untouched), plus `extractTemplateVars(text)` and `escapeHtml(value)`.
   - Save-time validation: refuse any `{{name}}` placeholder appearing in `subject`, `html`, or `text` that is not declared in `variables` (`422 TEMPLATE_UNKNOWN_VARIABLE`).
   - Runtime validation (confirmed **Q4 Option A**):
     - Send time (`POST /v1/emails`, `POST /v1/emails/batch`, `POST /api/v1/send/templates/:id/test-send`): refuse unknown/extra keys in caller-supplied `variables` (`422 TEMPLATE_UNKNOWN_VARIABLE`) **and** refuse missing variables that are referenced by `{{...}}` in `subject`, `html`, or `text` (`422 TEMPLATE_MISSING_VARIABLES`).
     - Preview time (`POST .../templates/:id/preview`): refuse unknown/extra keys in caller-supplied `variables` (`422 TEMPLATE_UNKNOWN_VARIABLE`), while allowing missing variables to render as `""` (empty string).
   - HTML-escape variable values **only** inside `html` (`&`, `<`, `>`, `"`, `'`); leave `subject` and `text` unescaped, and validate rendered `subject` for length (`1..255`) and disallowed ASCII control characters (`\r`, `\n`, `\0`, `0x00–0x1F`, `0x7F`) to block SMTP header injection.
4. **Templates Management — Dashboard (`/api/v1/send/templates`) & Public API (`/v1/templates`):**
   - Dashboard (`owner`, `developer` per BRD §26):
     - `GET /api/v1/send/templates` — cursor-paginated list (`limit` 1..100, default 20, optional `name` filter).
     - `POST /api/v1/send/templates` — create template + immutable version 1 (`current_version_id = version1.id`).
     - `GET /api/v1/send/templates/:id` — read template with all versions (`versionNo DESC`).
     - `POST /api/v1/send/templates/:id/versions` — append immutable version `MAX(version_no) + 1` inside a locked transaction (does **not** change `current_version_id`).
     - `PATCH /api/v1/send/templates/:id` — set or clear (`null`) `currentVersionId` (verified to belong to the same template) and/or rename `name`.
     - `DELETE /api/v1/send/templates/:id` — clear `current_version_id = NULL` then delete template and cascade-delete its `email_template_versions`; historical `send_messages` rows and stored rendered payloads remain untouched and deliverable.
     - `POST /api/v1/send/templates/:id/preview` — render current or specified `versionId` with sample `variables` (read-only, no DB writes, no quota consumed).
     - `POST /api/v1/send/templates/:id/test-send` — send a test email through the exact same `EmailService` pipeline as `POST /v1/emails` with `apiKeyId = null`, enforcing BR-19 (verified domain), BR-16 (trial verified recipients), active suppressions, daily quota, encrypted payload store, `send_messages.template_version_id`, and `send-delivery` BullMQ job.
   - Public Send API (`/v1/templates`, `apiKeyAuth` + `apiKeyRateLimiter` + `requireScope("full")`, BRD §31):
     - Same CRUD + versions + preview surface (`GET /`, `POST /`, `GET /:id`, `POST /:id/versions`, `PATCH /:id`, `DELETE /:id`, `POST /:id/preview`); `created_by = NULL` with `audit_log.actor_api_key_id` attribution (confirmed **Q1 Option A**).
5. **Send by Template (`POST /v1/emails` & `POST /v1/emails/batch`):**
   - Mutually exclusive Raw Mode vs Template Mode in `sendEmailSchema` (confirmed **Q3 Option A**), applying to both single and batch sends:
     - Raw Mode: `subject` + (`html` and/or `text`); `template`, `templateId`, `variables` forbidden.
     - Template Mode: either `template` (normalized template slug `name`) **or** `templateId` (UUID), mutually exclusive, plus optional `variables`; `subject`, `html`, `text` forbidden (`422 VALIDATION_FAILED`).
   - Tenant-scoped resolution (foreign tenant → `404 TEMPLATE_NOT_FOUND`), require non-null `current_version_id` (`422 TEMPLATE_NO_CURRENT_VERSION`), render into `EmailPayloadStore` (so delivery is immune to later template edits or deletion), and persist `send_messages.template_version_id`.
   - Batched template resolution in `POST /v1/emails/batch` (no N+1 lookups).
6. **Suppressions Management — Dashboard (`/api/v1/send/suppressions`) & Public API (`/v1/suppressions`):**
   - Dashboard (`owner`, `developer` per BRD §26) and Public API (`/v1/suppressions`, `apiKeyAuth` + `apiKeyRateLimiter` + `requireScope("full")`, BRD §31):
     - `GET` — cursor-paginated list with filters `email`, `reason`, `active` (when `active` is omitted, returns **all** rows — confirmed **Q5.2 Option A**).
     - `POST` — manually add 1..100 emails (`{ email }` or `{ emails }`), trimmed & lowercased, deduplicated, `reason = 'manual'`; already-active addresses skipped without error or downgrade.
     - `DELETE /:id` — soft-remove by UUID `:id` with required JSON body `{ reason }` (`1..1000` trimmed chars, confirmed **Q5.1 Option A**), setting `removed_at`, `removed_by` (`ctx.actor.userId` on dashboard, `NULL` on API key per **Q1 Option A**), `removed_reason`, and recording an `audit_log` row via `auditService.record(tx, ctx, ...)` in the same transaction (BR-21).
     - Complaints (`reason = 'complaint'`) are unconditionally refused (`403 SUPPRESSION_COMPLAINT_IMMUTABLE` + MySQL `CHECK`) and stay unchanged (BR-18).
     - No P13c reinstatement (confirmed **Q5.3 Option A**): after removing an active non-complaint suppression (including a `hard_bounce` that superseded a prior `manual` row), the address becomes eligible for sending immediately if no other active suppression exists.
     - No endpoint or job ever deletes a `suppressions` row (§28); `source_message_id` may point to a message later pruned by `SendLogRetentionService`.
7. **Automated Tests & Documentation (Stage 2):**
   - Replace placeholder tests in `templates/` and `suppressions/`; add/update unit, route, and concurrency tests across `platform/`, `templates/`, `suppressions/`, `emails/`, and `events/`; prepare real MySQL integration suite under `tests/integration/send/` (deferred to Pre-PR Gate execution).
   - Deliver `IMPLEMENTATION_REPORT.md`, `AGENT/PR/send-templates-suppressions.md`, API testing docs under `AGENT/api/testing/`, project-context updates, and targeted Postman collection updates in Stage 2.

### 1.2 Out of Scope
- Unsubscribe link handling / automatic `unsubscribe` suppression ingestion (future Send task; `unsubscribe` enum value is already supported for listing, filtering, and manual removal).
- P13c shadow-row / superseded-manual reinstatement (explicitly declined in **Q5.3 Option A**).
- Executing database migrations, `prisma generate`, seeding, or real MySQL/Redis integration tests during Stage 1 or Stage 2 (strictly deferred to a separately approved Pre-PR Verification Gate).

### 1.3 Acceptance Criteria
1. A developer creates a template (with version 1), saves new immutable versions (2, 3, ...), chooses the active `current_version_id`, previews it with sample values, and sends a test email through the full send pipeline without needing an API key.
2. `POST /v1/emails` (and batch) with a template (`template` name or `templateId` UUID) renders and sends the template's current version, saves `send_messages.template_version_id`, never mutates old versions, refuses unknown or missing variables, and HTML-escapes variable values inside `html`.
3. Deleting a template deletes its associated `email_template_versions`, while historical `send_messages` rows and their rendered payloads in `EmailPayloadStore` remain preserved and deliverable.
4. The suppression list shows every blocked address with its reason and filters (`email`, `reason`, `active`), and an active address is refused by `POST /v1/emails` (and sendable again immediately after manual removal with a written reason).
5. Developers add addresses by hand (trimmed/lowercased, already-active skipped) and remove non-complaint rows by UUID with a written reason; every removal is recorded in `audit_log` via `record()`.
6. A complaint cannot be removed via the dashboard, the public API, or a direct SQL `UPDATE` (enforced by MySQL `CHECK`), and blank/whitespace-only `removed_reason` is rejected by both Zod and MySQL `CHECK`.
7. Templates and suppressions work consistently through `/v1/templates` and `/v1/suppressions` with a `full`-scope API key, and cross-tenant IDs/names return `404`.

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
  - `§32` & `MailReal-Desktop-Complete.html`: Screens `9.4 القوالب`, `9.5 محرر القالب`, `9.9 قائمة الإيقاف`.
- **Schema Lessons (`AGENT/foundation/schema_lessons.txt`, lines 4248–4489):**
  - `email_templates`: `id`, `tenant_id` (FK → `tenants`), `name` (`UNIQUE (tenant_id, name)`), `current_version_id` (nullable FK → `email_template_versions`).
  - `email_template_versions`: `id`, `template_id` (FK → `email_templates`), `version_no` (`>= 1`, `UNIQUE (template_id, version_no)`), `subject`, `html` (`MEDIUMTEXT` per `Schema_send`), `text` (optional), `variables` (`JSON`), `created_by` (FK → `users`; made nullable per confirmed **Q1 Option A**). Immutable rows; every edit = new version.
  - `send_messages`: `api_key_id` (optional FK in Schema Lessons; no SQL FK due to monthly partitioning — aligned to nullable per confirmed **Q2 Option A**), `template_version_id` (optional, zero SQL FK due to partitioning).
  - `suppressions`: `id`, `tenant_id`, `email`, `reason` (`hard_bounce | complaint | manual | unsubscribe`), `source_message_id` (nullable, no SQL FK), `created_at`, `removed_at` (forbidden when `reason = 'complaint'`), `removed_by` (nullable FK → `users`), `removed_reason` (required non-empty when `removed_at` is set), `active_email` VIRTUAL generated column + `UNIQUE (tenant_id, active_email)`.
- **Backend Architecture (`AGENT/foundation/architecture.txt` & `AGENT/project-context/`):**
  - `§5`: Cross-module calls strictly via public `index.ts` (`platform/index.ts`, `identity/index.ts`, `domains/index.ts`); `0` circular dependencies (`npm run check:circular`).
  - `§11`: Tenant isolation (`forTenant` / explicit `tenant_id`, `PLATFORM_GLOBAL_MODELS` for child models without `tenant_id`, `404` on cross-tenant access).
  - `§12`: Hand-written CHECKs and generated columns documented in `prisma/README.md`.
  - `§15`: Cursor-paginated lists `{ items, nextCursor }` with `limit` default 20, max 100.

### 2.2 Codebase Cross-Check Findings (Verified Against `origin/main` @ `b6454d3`)
1. **`origin/main` Alignment Verified:** `origin/main` (`b6454d3 Merge pull request #67 from metasoftware-2030/feat/send-webhooks`) is byte-for-byte identical to the tree inspected during discovery; all Send predecessors (`send-emails`, `send-events`, `customer-webhooks`) are merged on `origin/main`.
2. **Empty Stubs Confirmed:** All files in `src/modules/send/templates/` and `src/modules/send/suppressions/` are empty; `template.service.test.ts` and `suppression.service.test.ts` contain only `test.todo(...)`. Neither router is mounted in `send.router.ts` or `public-api.router.ts`.
3. **`suppressions` Table & Existing CHECKs Verified:** `20261130120000_send_messages_events_suppressions_usage/migration.sql` already defines `active_email VIRTUAL`, `UNIQUE (tenant_id, active_email)`, `suppressions_no_remove_complaint_chk`, and `suppressions_removed_reason_chk` (`(removed_at IS NULL) = (removed_reason IS NULL)`). Adding `suppressions_removed_reason_non_empty_chk` closes the blank-string gap at MySQL level, and adding `(tenant_id, created_at, id)` avoids filesorts on cursor listing.
4. **Retention Safety Verified:** `PrismaEventRepository.deleteExpiredBatch` deletes only `webhook_event_dispatches`, `send_events`, and `send_messages` — it never deletes `suppressions`, `email_templates`, or `email_template_versions`.
5. **`send_messages` Columns Verified:** Currently missing `template_version_id`, and `api_key_id` is `CHAR(36) NOT NULL`. Both are addressed by the approved schema changes (`Q2 Option A` + `template_version_id`), with zero SQL foreign keys on partitioned `send_messages`.
6. **`renderTemplate` Reuse Verified:** `src/modules/platform/notifications/template.renderer.ts` uses `/\{\{\s*([\w.]+)\s*\}\}/g` and is called only with 2 arguments by `notification.service.ts` and `notification.jobs.ts`. Adding an optional 3rd parameter `{ escapeHtml?: boolean }` (default `false`) plus `extractTemplateVars` and `escapeHtml` is 100% backward-compatible.
7. **`auditService.record(tx, ctx, ...)` Verified:** `PrismaAuditRepository.record` already supports both `ctx.actor.kind === "user"` (`actorUserId`) and `ctx.actor.kind === "apiKey"` (`actorApiKeyId`), satisfying `audit_log_exactly_one_actor_chk`.
8. **Response Envelopes Verified:** Sharing controllers between dashboard and `/v1` (`{ data: ... }` for `200`/`201`/`202`, `204` for template delete) matches `webhook.controller.ts` and `send-domain.controller.ts`, while `/v1/emails` remains unwrapped for backward compatibility.

---

## 3. Confirmed Requirements, Questions & Answers, and Decision History

### 3.1 Questions & Answers (All Resolved — 0 Open Questions Remaining)

| ID | Question | Confirmed Answer | Status | Impact on Plan & Implementation |
|---|---|---|---|---|
| **Q1** | `email_template_versions.created_by` & `suppressions.removed_by` on `/v1` API-key requests (where no human `userId` exists) | **Option A:** `created_by` is nullable (`CHAR(36) NULL`, `ON DELETE SET NULL`), matching `suppressions.removed_by`; API-key calls store `NULL` and record exact actor attribution (`actor_api_key_id`) in `audit_log` in the same transaction. | **Confirmed by User** | `EmailTemplateVersion.createdBy` is `String?`; no lookup/attribution to `api_keys.created_by`; `auditService.record(tx, ctx, ...)` called in TX for all template & suppression mutations. |
| **Q2** | `send_messages.api_key_id` nullability for dashboard `POST /api/v1/send/templates/:id/test-send` | **Option A:** Alter `send_messages.api_key_id` to `CHAR(36) NULL` (matching Schema Lessons; approved for experimental DB); document partitioned-table `ALGORITHM=COPY` implications. | **Confirmed by User** | `EmailService` exposes shared `sendTemplateTestEmail` with `apiKeyId = null` (while `/v1/emails*` remains strictly `apiKeyAuth` with non-null `apiKeyId`); `SendMessageRecord`, `GetEmailResult`, `LogItemDto`, and CSV export support `apiKeyId: string | null`; `LogService.detail` skips `findApiKeyName` when `null`. |
| **Q3** | `POST /v1/emails` (and `/batch`) template selector contract & exclusivity with `subject`/`html`/`text` | **Option A:** Raw Mode (`subject` + `html`/`text`) and Template Mode (`template` slug name **or** `templateId` UUID, mutually exclusive, plus optional `variables`) are strictly mutually exclusive; applies to both `/v1/emails` and `/v1/emails/batch`. | **Confirmed by User** | `sendEmailSchema` enforces strict mutual exclusivity; `email.service.ts` resolves by `name` or `id` (batched in `sendBatch`). |
| **Q4** | Runtime variable validation at send time vs preview time | **Option A:** Reject unknown/extra keys in `variables` (`422 TEMPLATE_UNKNOWN_VARIABLE`) on both send and preview; reject missing required variables (referenced as `{{name}}` in `subject`/`html`/`text`) at send time (`422 TEMPLATE_MISSING_VARIABLES`), while allowing missing variables to render as `""` during preview. | **Confirmed by User** | `template.render.ts` exposes `renderTemplateVersion(version, values, { allowMissingVars: boolean })` with `allowMissingVars: false` for send/test-send and `true` for preview. |
| **Q5.1** | Suppression removal identifier & payload | **Option A:** Delete/remove by UUID (`DELETE .../suppressions/:id`) with required JSON body `{ reason }`. | **Confirmed by User** | Consistent across `/api/v1/send/suppressions/:id` and `/v1/suppressions/:id`; cross-tenant UUID → `404 SUPPRESSION_NOT_FOUND`. |
| **Q5.2** | Default behavior of `GET .../suppressions` when `?active` query param is omitted | **Option A:** Return all suppression records (active + historical removed); `?active=true` returns `removed_at IS NULL`, `?active=false` returns `removed_at IS NOT NULL`. | **Confirmed by User** | Unambiguous optional boolean filter in `listSuppressionsQuerySchema` and `suppression.repository.ts`. |
| **Q5.3** | P13c manual-row reinstatement after removing a `hard_bounce` that superseded a prior `manual` row | **Option A:** Do **not** implement P13c reinstatement. Manual removal of an active `hard_bounce` (or `manual`/`unsubscribe`) is allowed with a written reason, making the address eligible for sending immediately if no other active suppression exists. Complaints remain non-removable. | **Confirmed by User** | `SuppressionService.remove` updates only the targeted active non-complaint row; no shadow-row reinstatement logic; documented in `KNOWN_LIMITATIONS_AND_RISKS.md`. |
| **Q6.1** | `email_templates.name` format & normalization | **Option A:** Normalize via `trim().toLowerCase()` and enforce slug regex `^[a-z0-9][a-z0-9._-]{0,119}$` (`1..120` chars). | **Confirmed by User** | Applied on create, rename (`PATCH`), `GET ?name=`, and `POST /v1/emails` `template` lookup; avoids `utf8mb4_0900_ai_ci` case-mismatch surprises. |
| **Q6.2** | Hardening `suppressions.removed_reason` at MySQL CHECK level | **Option A:** Add `suppressions_removed_reason_non_empty_chk` (`CHECK (removed_reason IS NULL OR CHAR_LENGTH(TRIM(removed_reason)) > 0)`) in addition to Zod validation. | **Confirmed by User** | Added in migration SQL, documented in `prisma/README.md`, and verified in real-DB constraint integration tests (Pre-PR Gate). |
| **AC-1** | Template deletion vs historical `send_messages` & payloads | Confirmed: deleting a template cascades to `email_template_versions`; historical `send_messages` and stored rendered payloads remain preserved and deliverable; zero SQL FK from partitioned `send_messages` to `email_template_versions`. | **Confirmed by User** | Delete TX sets `current_version_id = NULL` then deletes `email_templates` (cascading `email_template_versions`); rendered payload is persisted in `EmailPayloadStore` at send acceptance time; no FK on `send_messages`. |

### 3.2 Decision & Revision History

| Date / Rev | Decision | Alternatives Rejected | Approved By |
|---|---|---|---|
| 2026-12-02 (Rev. 1 → Rev. 2) | **Q1 Option A** — Nullable `email_template_versions.created_by` & `suppressions.removed_by` (`NULL` on API-key calls; `audit_log.actor_api_key_id` for attribution) | Option B (attribute to `api_keys.created_by`), Option C (hybrid) | User (Stage 1 Q&A) |
| 2026-12-02 (Rev. 1 → Rev. 2) | **Q2 Option A** — Nullable `send_messages.api_key_id` (`ALGORITHM=COPY` on partitioned table; experimental DB) for dashboard test-send | Option B (require an active API key for dashboard test-send) | User (Stage 1 Q&A) |
| 2026-12-02 (Rev. 1 → Rev. 2) | **Q3 Option A** — Mutually exclusive Raw Mode vs Template Mode (`template` name or `templateId` UUID + `variables`) on both `/v1/emails` and `/v1/emails/batch` | Option B (name only), Option C (allow subject override in template mode) | User (Stage 1 Q&A) |
| 2026-12-02 (Rev. 1 → Rev. 2) | **Q4 Option A** — Reject unknown keys on send & preview; reject missing referenced variables on send; render missing variables as `""` on preview | Option B (save-time check only; ignore unknown & blank missing at runtime) | User (Stage 1 Q&A) |
| 2026-12-02 (Rev. 1 → Rev. 2) | **Q5.1/5.2/5.3 Option A** — `DELETE /:id` with `{ reason }`, `GET` without `active` returns all rows, no P13c reinstatement | Option B (`active=true` default and/or P13c reinstatement) | User (Stage 1 Q&A) |
| 2026-12-02 (Rev. 1 → Rev. 2) | **Q6.1/6.2 Option A** — Lowercase slug `^[a-z0-9][a-z0-9._-]{0,119}$` for template `name`; add `suppressions_removed_reason_non_empty_chk` CHECK | Arbitrary string names; Zod-only blank-reason check | User (Stage 1 Q&A) |
| 2026-12-02 (Rev. 2) | **Additional Confirmations** — Template delete cascades versions, preserves `send_messages` & rendered payloads, zero SQL FK from `send_messages` | Restricting template delete while referenced by logs | User (Stage 1 Q&A) |

### 3.3 Remaining Ambiguities or Conflicts
**None.** All 6 open questions (`Q1`–`Q6`) and template-deletion / partitioning constraints have been explicitly resolved and verified consistent with BRD v1.8, Schema Lessons, `prisma/README.md`, and `origin/main` (`b6454d3`).

---

## 4. Existing Functionality & Components to Reuse

| Component / Helper | Location | How Reused |
|---|---|---|
| `renderTemplate` | `src/modules/platform/index.ts` → `src/modules/platform/notifications/template.renderer.ts` | Extended with optional `{ escapeHtml?: boolean }` (default `false`), plus `extractTemplateVars` & `escapeHtml` exports; used for template preview, test-send, and `POST /v1/emails` rendering |
| `EmailService`, `EmailRepository`, `EmailPayloadStore` | `src/modules/send/emails/` | Reused for template-based `POST /v1/emails`, `POST /v1/emails/batch`, and dashboard `POST /api/v1/send/templates/:id/test-send` so all BR-19, BR-16, suppression, quota, idempotency, storage, and worker rules apply identically |
| `normalizeEmailAddress`, `hasDisallowedControlChars`, `emailStringSchema`, `tagsSchema` | `src/modules/send/emails/email.schemas.ts` | Reused for suppression email normalization (`trim().toLowerCase()`), rendered subject header-injection checks, and test-send address/tags validation |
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

### 5.1 Modified Files (Stage 2 Only)
1. `prisma/schema/send.prisma` — Add `EmailTemplate` and `EmailTemplateVersion` models; update `SendMessage` (`apiKeyId String?`, `templateVersionId String?`); add `@@index([tenantId, createdAt, id])` on `Suppression`.
2. `prisma/schema/identity.prisma` — Add `emailTemplates EmailTemplate[]` relation on `Tenant` and `createdEmailTemplateVersions EmailTemplateVersion[] @relation("EmailTemplateVersionCreator")` on `User`.
3. `prisma/README.md` — Add new section documenting `email_templates`, `email_template_versions` (`CHECK (version_no >= 1)`), `send_messages` partitioned-table DDL (`ADD COLUMN template_version_id` via `INSTANT`, `MODIFY COLUMN api_key_id NULL` via `COPY`, zero SQL FKs, partition & MVI preservation), `suppressions_removed_reason_non_empty_chk`, `suppressions_tenant_created_id_idx`, and circular-FK deletion handling.
4. `src/core/db/tenant-scope.ts` — Add `"EmailTemplateVersion"` to `PLATFORM_GLOBAL_MODELS` with explanatory comment.
5. `src/core/errors/error-codes.ts`, `src/core/errors/messages.en.ts`, `src/core/errors/messages.ar.ts` — Add localized bilingual codes:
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
7. `src/modules/send/emails/email.schemas.ts` — Extend `sendEmailSchema` to mutually exclusive Raw Mode vs Template Mode (`template` slug or `templateId` UUID + optional `variables`); export reusable `emailStringSchema`, `tagsSchema`, and `templateVariablesValuesSchema`.
8. `src/modules/send/emails/email.repository.ts` — Add `templateVersionId: string | null` and `apiKeyId: string | null` to `SendMessageRecord`, `NewSendMessageRow`, `sendMessageSelect()`, `mapMessageRow()`, and `commitAcceptedMessages()` `INSERT INTO send_messages`.
9. `src/modules/send/emails/email.service.ts` — Inject optional `TemplateRepository` (acyclic intra-module dependency); resolve & render templates for `sendEmail` and `sendBatch` (batched lookup by names & IDs); add `sendTemplateTestEmail(ctx, input)` sharing the exact same pre-check, quota, payload-store, DB-commit, and BullMQ enqueue pipeline with `apiKeyId = null`; expose `templateVersionId` and `apiKeyId: string | null` in `GetEmailResult`.
10. `src/modules/send/events/event.service.ts` — Update `LogItemDto` (`apiKeyId: string | null`, `templateVersionId: string | null`), skip `findApiKeyName` when `message.apiKeyId === null`, and output `""` in CSV export when `apiKeyId` is `null`.
11. `src/modules/send/send.router.ts` — Mount `/templates` (`dashboardTemplateRoutes`) and `/suppressions` (`dashboardSuppressionRoutes`).
12. `src/modules/send/public-api.router.ts` — Mount `/templates` (`publicTemplateRoutes`) and `/suppressions` (`publicSuppressionRoutes`).
13. `src/modules/send/index.ts` — Export template and suppression services, repositories, schemas, render helper, and routers.

### 5.2 Filled / Created Files (Stage 2 Only)
1. `prisma/migrations/<timestamp>_send_templates_and_suppression_checks/migration.sql` — Additive migration SQL (prepared only; never executed in Stage 2).
2. `src/modules/send/templates/template.render.ts` — Pure leaf helper: save-time undeclared placeholder check (`assertDeclaredTemplateVariables`) and runtime render + validation (`renderTemplateVersion` with `allowMissingVars` flag, HTML escaping in `html` only via `renderTemplate` from `platform/index.ts`, rendered subject length & control-char guard).
3. `src/modules/send/templates/template.schemas.ts` — Strict Zod schemas for create, add-version, update (set/clear current version or rename), list query + keyset cursor, preview, test-send, and params.
4. `src/modules/send/templates/template.repository.ts` — Parameterized SQL / Prisma data access with `SELECT ... FOR UPDATE` on `email_templates` for `MAX(version_no) + 1`, tenant-scoped reads/updates/deletes (clearing `current_version_id = NULL` before delete), and batch lookup by names/IDs for `POST /v1/emails/batch`.
5. `src/modules/send/templates/template.service.ts` — Business logic: variable declaration validation, immutable version creation with deadlock/unique retry, current-version switching, preview, test-send delegation to `EmailService`, and audit logging inside transactions.
6. `src/modules/send/templates/template.controller.ts` — Thin Express handlers (`res.status(...).json({ data })` / `204`).
7. `src/modules/send/templates/template.routes.ts` — `dashboardTemplateRoutes` and `publicTemplateRoutes`.
8. `src/modules/send/suppressions/suppression.schemas.ts` — Strict Zod schemas for list filters (`email`, `reason`, `active`, `limit`, `cursor`) + keyset cursor, add (`{ email }` or `{ emails }`), remove (`{ reason }`), and `:id` param.
9. `src/modules/send/suppressions/suppression.repository.ts` — Tenant-scoped filtered cursor query, transactional manual add with `ER_DUP_ENTRY` skip handling on `suppressions_tenant_id_active_email_uq`, locked soft-removal returning before/after state.
10. `src/modules/send/suppressions/suppression.service.ts` — Business logic: normalization, manual add + audit, removal + BR-18 complaint guard + BR-21 `auditService.record(tx, ctx, ...)` in the same transaction.
11. `src/modules/send/suppressions/suppression.controller.ts` — Thin Express handlers.
12. `src/modules/send/suppressions/suppression.routes.ts` — `dashboardSuppressionRoutes` and `publicSuppressionRoutes`.
13. Tests:
    - `src/modules/platform/notifications/template.renderer.test.ts`
    - `src/modules/send/templates/template.service.test.ts` (replace placeholder)
    - `src/modules/send/templates/template.routes.test.ts`
    - `src/modules/send/suppressions/suppression.service.test.ts` (replace placeholder)
    - `src/modules/send/suppressions/suppression.routes.test.ts`
    - Updates to `src/modules/send/emails/email.schemas.test.ts`, `email.service.test.ts`, `email.routes.test.ts`, `email.repository.test.ts`, and `src/modules/send/events/event.service.test.ts`
    - Real MySQL integration suite: `tests/integration/send/templates-suppressions.integration.test.ts` (authored in Stage 2; executed only in a separately approved Pre-PR Verification Gate).

---

## 6. Integrations & Dependencies

- **Cross-Module Boundaries (Architecture §5, `0` circular dependencies):**
  - `send` → `platform` (`renderTemplate`, `extractTemplateVars`, `escapeHtml` via `src/modules/platform/index.ts`).
  - `send` → `identity` (`auditService` via `src/modules/identity/index.ts`).
  - `send` → `domains` (`findDomainByNameForTenant` via `src/modules/domains/index.ts`, already used by `email.service.ts`).
- **Intra-Module Direction inside `src/modules/send/` (strict acyclic DAG):**
  - `template.render.ts` → `platform/index.ts`, `email.schemas.ts` (leaf helper, zero dependency on `email.service.ts` or `template.service.ts`).
  - `template.repository.ts` → `core/db/client.ts` (leaf repository).
  - `email.service.ts` → `template.repository.ts` + `template.render.ts`.
  - `template.service.ts` → `template.repository.ts` + `template.render.ts` + `email.service.ts` (for `test-send`).
  - `suppression.*` → `email.schemas.ts` (`normalizeEmailAddress`, `emailStringSchema`) + `identity/index.ts` (`auditService`).
  - Verified with `npm run check:circular` (`0` cycles).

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
/// `created_by` is nullable (Q1 Option A): populated with userId for dashboard calls,
/// NULL for `/v1` API-key calls (exact attribution is recorded in `audit_log`).
model EmailTemplateVersion {
  id                 String          @id @default(uuid()) @db.Char(36)
  templateId         String          @map("template_id") @db.Char(36)
  versionNo          Int             @map("version_no")
  subject            String          @db.VarChar(500)
  html               String          @db.MediumText
  text               String?         @db.Text
  variables          Json
  createdBy          String?         @map("created_by") @db.Char(36)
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
  - `apiKeyId String? @map("api_key_id") @db.Char(36)` (confirmed **Q2 Option A**; zero SQL FK)
  - `templateVersionId String? @map("template_version_id") @db.Char(36)` (zero SQL FK)
- **`Suppression`:**
  - Add `@@index([tenantId, createdAt, id], map: "suppressions_tenant_created_id_idx")`

### 7.2 Migration SQL Structure & Partitioned-Table Implications
File: `prisma/migrations/<timestamp>_send_templates_and_suppression_checks/migration.sql`
- Explicit `DEFAULT CHARACTER SET utf8mb4 COLLATE utf8mb4_0900_ai_ci` on all new tables.
- Create `email_templates` (initially without the `current_version_id` FK), create `email_template_versions` with `CONSTRAINT email_template_versions_version_no_chk CHECK (version_no >= 1)`, then add FKs:
  - `email_templates.tenant_id` → `tenants(id)` `ON DELETE CASCADE ON UPDATE CASCADE`
  - `email_template_versions.template_id` → `email_templates(id)` `ON DELETE CASCADE ON UPDATE CASCADE`
  - `email_template_versions.created_by` → `users(id)` `ON DELETE SET NULL ON UPDATE CASCADE`
  - `email_templates.current_version_id` → `email_template_versions(id)` `ON DELETE SET NULL ON UPDATE CASCADE`
- **Partitioned `send_messages` DDL Implications (split into two statements, zero SQL FKs):**
  1. `ALTER TABLE send_messages ADD COLUMN template_version_id CHAR(36) NULL, ALGORITHM=INSTANT;`
     - Appended at the end of the table with no `AFTER` clause → instant metadata-only operation in MySQL 8.0.12+ (no table rebuild, no DML blocking).
     - **Zero SQL FK:** MySQL InnoDB forbids foreign keys referencing or declared on partitioned tables; `send_messages.template_version_id` is stored as a plain nullable `CHAR(36)` UUID so historical messages survive template/version deletion untouched.
  2. `ALTER TABLE send_messages MODIFY COLUMN api_key_id CHAR(36) NULL, ALGORITHM=COPY;`
     - Changing `NOT NULL` → `NULL` in InnoDB requires `ALGORITHM=COPY`: MySQL rebuilds every monthly partition (`p2026_11`..`p2027_12` + `p_max`) and blocks concurrent DML on `send_messages` for the duration of the copy.
     - Approved for the experimental/pre-launch database (**Q2 Option A**); for any future populated environment, apply in a maintenance window with intake and workers paused.
     - Must preserve all 15 `RANGE COLUMNS (created_at)` partitions and all 3 hand-written multi-valued indexes (`send_messages_tenant_{to,cc,bcc}_mvi`) — verified via `SHOW CREATE TABLE send_messages` at the Pre-PR Verification Gate.
- **`suppressions` DDL:**
  1. `ALTER TABLE suppressions ADD INDEX suppressions_tenant_created_id_idx (tenant_id, created_at, id), ALGORITHM=INPLACE, LOCK=NONE;`
  2. `ALTER TABLE suppressions ADD CONSTRAINT suppressions_removed_reason_non_empty_chk CHECK (removed_reason IS NULL OR CHAR_LENGTH(TRIM(removed_reason)) > 0);`
  - Preserves existing `active_email VIRTUAL`, `UNIQUE (tenant_id, active_email)`, `suppressions_no_remove_complaint_chk`, and `suppressions_removed_reason_chk` (neither existing nor new CHECK references `removed_by`, keeping `ON DELETE SET NULL` valid).

---

## 8. API Endpoints & Validation Changes

All schemas use Zod `.strict()` via `validate({ body, query, params })`. Cursor pagination follows `{ items, nextCursor }` with `limit` default `20`, max `100`, ordered `(created_at DESC, id DESC)`.

### 8.1 Templates Endpoints

| Method | Dashboard Path (`/api/v1/send/templates`) | Public Path (`/v1/templates`) | Status Guard | Role / Scope | HTTP | Purpose |
|---|---|---|---|---|---|---|
| `GET` | `/` | `/` | `read-only` | `owner`, `developer` / `full` | `200` | List templates (cursor + optional `name` filter) |
| `POST` | `/` | `/` | `full` | `owner`, `developer` / `full` | `201` | Create template with immutable version 1 (`current_version_id = v1.id`) |
| `GET` | `/:id` | `/:id` | `read-only` | `owner`, `developer` / `full` | `200` | Read template with all versions (`versionNo DESC`) |
| `POST` | `/:id/versions` | `/:id/versions` | `full` | `owner`, `developer` / `full` | `201` | Save new immutable version (`MAX + 1`; does **not** change `current_version_id`) |
| `PATCH` | `/:id` | `/:id` | `full` | `owner`, `developer` / `full` | `200` | Set or clear (`null`) `currentVersionId` and/or rename `name` |
| `DELETE` | `/:id` | `/:id` | `full` | `owner`, `developer` / `full` | `204` | Delete template & cascade-delete its versions (preserves `send_messages` & payloads) |
| `POST` | `/:id/preview` | `/:id/preview` | `read-only` | `owner`, `developer` / `full` | `200` | Render `currentVersionId` or specified `versionId` with sample `variables` |
| `POST` | `/:id/test-send` | *(dashboard only)* | `full` | `owner`, `developer` | `202` | Send test email through full `EmailService` pipeline (`apiKeyId = null`) |

**Key Validation Rules (`template.schemas.ts`):**
- `name`: `trim().toLowerCase()`, `1..120` chars matching `^[a-z0-9][a-z0-9._-]{0,119}$` (confirmed **Q6.1 Option A**).
- `subject`: `1..500` chars (allows `{{placeholders}}`; **rendered** subject must be `1..255` chars with no ASCII control chars).
- `html`: `1..2_097_152` chars (fits `MEDIUMTEXT` and `EmailPayloadStore` 8 MiB encrypted cap).
- `text`: optional nullable string, up to `524_288` chars.
- `variables` (declaration array): optional (default `[]`), up to `50` unique names matching `^[a-zA-Z_][a-zA-Z0-9_.]*$` (max `64` chars, no trailing or consecutive dots).
- `variables` (runtime values map): `Record<string, string | number | boolean>`, max `50` entries, max `10_000` chars per stringified value.
- `test-send` body (`.strict()`): `{ from, to, cc?, bcc?, replyTo?, versionId?, variables?, tags? }` (reusing `emailStringSchema`, recipient caps `1..50`, `tagsSchema`).

### 8.2 Send Email by Template (`POST /v1/emails` & `POST /v1/emails/batch`)
- Existing Raw Mode payloads (`{ from, to, subject, html?, text?, ... }`) remain 100% backward-compatible.
- Template Mode (strictly mutually exclusive with `subject`, `html`, `text`, confirmed **Q3 Option A**):
  - Accepts either `template` (slug name, trimmed & lowercased) **or** `templateId` (UUID) — mutually exclusive — plus optional `variables`.
  - Applies identically to single sends (`POST /v1/emails`) and batch items (`POST /v1/emails/batch`).
- Response (`202` single / `202|207` batch): existing `SentMessageResult` shape (with rendered `subject`); `GET /v1/emails/:id` and `GET /api/v1/send/logs*` include `templateVersionId: string | null` and `apiKeyId: string | null`.

### 8.3 Suppressions Endpoints

| Method | Dashboard Path (`/api/v1/send/suppressions`) | Public Path (`/v1/suppressions`) | Status Guard | Role / Scope | HTTP | Purpose |
|---|---|---|---|---|---|---|
| `GET` | `/` | `/` | `read-only` | `owner`, `developer` / `full` | `200` | List suppressions (`?email&reason&active&limit&cursor`; omitted `active` = all rows) |
| `POST` | `/` | `/` | `full` | `owner`, `developer` / `full` | `201` | Add 1..100 emails manually (`{ email }` or `{ emails }`) |
| `DELETE` | `/:id` | `/:id` | `full` | `owner`, `developer` / `full` | `200` | Soft-remove suppression by UUID with `{ reason }` (`complaint` refused) |

**Key Validation Rules (`suppression.schemas.ts`):**
- `GET` query (`.strict()`): `email` (optional trimmed lowercased string, max 320), `reason` (`hard_bounce | complaint | manual | unsubscribe`), `active` (`"true" | "false"` transformed to boolean; omitted = all rows per **Q5.2 Option A**), `limit` (`1..100`, default `20`), `cursor` (base64url `{ t, id }`).
- `POST` body (`.strict()`): union of `{ email: emailStringSchema }` or `{ emails: z.array(emailStringSchema).min(1).max(100) }`; normalized via `normalizeEmailAddress` (`trim().toLowerCase()`) and deduplicated.
- `DELETE /:id`: params `{ id: uuid }` (`.strict()`); body `{ reason: z.string().trim().min(1).max(1000) }` (`.strict()`, confirmed **Q5.1 Option A**).

---

## 9. Authentication, Authorization, Security & Tenant Isolation

- **Guard Order (BRD §25 → §26 → validation):**
  - Dashboard (`/api/v1/send/templates*`, `/api/v1/send/suppressions*`): `requireAuth` → `requireStatus("read-only" | "full")` → `requireRole("owner", "developer")` → `validate(...)` → controller.
  - Public API (`/v1/templates*`, `/v1/suppressions*`): `apiKeyAuth` → `apiKeyRateLimiter()` → `requireStatus("read-only" | "full")` → `requireScope("full")` → `validate(...)` → controller.
  - `POST /v1/emails` & `POST /v1/emails/batch`: unchanged (`apiKeyAuth` → `apiKeyRateLimiter()` → `requireStatus("full")` → `requireScope("send_only", "full")` → `validate(...)`). `send_only` keys are refused (`403 INSUFFICIENT_SCOPE`) on `/v1/templates*` and `/v1/suppressions*`, while they can still send using an existing tenant template via `POST /v1/emails`.
- **Tenant Isolation:**
  - Every query uses `ctx.actor.tenantId` exclusively.
  - `EmailTemplateVersion` is listed in `PLATFORM_GLOBAL_MODELS` (`src/core/db/tenant-scope.ts`) and NEVER queried without first scoping through `email_templates.tenant_id = ctx.actor.tenantId`.
  - Cross-tenant template ID/name, version ID, or suppression ID ALWAYS returns `404` (`TEMPLATE_NOT_FOUND`, `TEMPLATE_VERSION_NOT_FOUND`, `SUPPRESSION_NOT_FOUND`).
  - Same email can be active in Tenant A and unsuppressed in Tenant B (`UNIQUE (tenant_id, active_email)` is tenant-scoped).
- **XSS & Header Injection Prevention:**
  - Values substituted into `html` are HTML-escaped (`&`, `<`, `>`, `"`, `'`) via `renderTemplate(version.html, values, { escapeHtml: true })`.
  - Rendered `subject` is validated with `hasDisallowedControlChars(renderedSubject)` and length `1..255` before sending or previewing.
- **Audit Logging (BR-21):**
  - Recorded inside the same MySQL transaction via `auditService.record(tx, ctx, ...)` (automatically attributing `actorUserId` for dashboard calls and `actorApiKeyId` for `/v1` API-key calls):
    - `send.suppression.remove` (`targetType: "suppression"`, before/after including `email`, `reason`, `removedAt`, `removedBy`, `removedReason`).
    - `send.suppression.add` (`targetType: "suppression"`, added count & normalized emails).
    - `send.template.create`, `send.template.version_create`, `send.template.update`, `send.template.delete` (metadata only — never storing raw HTML bodies in `audit_log`).
- **Log Redaction:** Never log email bodies, template HTML, variable values, or API keys in pino logs or error details.

---

## 10. Concurrency Risks, Invariants, Locking, Constraints & Retry Strategy

*(Mail/domain `L1–L8` tables are not mutated by this feature; Send's lock ordering is documented below.)*

| Shared Resource & Invariant | Possible Race Condition | Rows Locked (`SELECT ... FOR UPDATE`) | DB Constraints | Deadlock / Conflict & Retry Strategy |
|---|---|---|---|---|
| **Template version sequence (`version_no = MAX + 1`, immutable)** | Two concurrent saves on the same template both read `MAX(version_no) = 1` and attempt `version_no = 2` | `email_templates WHERE id = ? AND tenant_id = ? FOR UPDATE` inside the same TX as `SELECT COALESCE(MAX(version_no), 0)` + `INSERT` | `UNIQUE (template_id, version_no)`, `CHECK (version_no >= 1)` | Serialized by parent `email_templates` row lock; wrapped in `withDeadlockRetry` (max 3 attempts) also retrying on `P2002` (`ER_DUP_ENTRY`) on `version_no` only; safe (no external side effects in TX) |
| **Template name uniqueness (`(tenant_id, name)`)** | Concurrent creates or renames claiming the same normalized slug in one tenant | `UNIQUE` check + `email_templates FOR UPDATE` on rename | `UNIQUE (tenant_id, name)` | `P2002` / `ER_DUP_ENTRY` mapped to `409 TEMPLATE_NAME_EXISTS` (never retried) |
| **Current-version switch vs template delete** | Concurrent `PATCH` updating `current_version_id` while `DELETE` deletes template | Both lock `email_templates WHERE id = ? AND tenant_id = ? FOR UPDATE` first; `DELETE` sets `current_version_id = NULL` then deletes row (cascading versions) | FK `current_version_id → email_template_versions(id) ON DELETE SET NULL`, FK `template_id → email_templates(id) ON DELETE CASCADE` | Loser sees 0 rows (`404 TEMPLATE_NOT_FOUND`); historical `send_messages` & rendered payloads unaffected |
| **Active suppression uniqueness (`(tenant_id, active_email)`) on manual add** | Concurrent `POST /suppressions` or concurrent delivery-result hard-bounce/complaint inserting the same active email | Query active rows in TX; insert missing emails in ascending normalized email order | `active_email VIRTUAL`, `UNIQUE (tenant_id, active_email)` | Per-email `ER_DUP_ENTRY` (1062) on `suppressions_tenant_id_active_email_uq` caught and classified as `skipped` (idempotent; never downgrades active `hard_bounce`/`complaint`); deadlock/lock-timeout retried via `withDeadlockRetry` |
| **Suppression removal & complaint immutability (BR-18, BR-21)** | Concurrent `DELETE /suppressions/:id` (double removal) or concurrent `DeliveryResultService` upgrading `manual → complaint` while user removes `manual` | `SELECT ... FROM suppressions WHERE id = ? AND tenant_id = ? FOR UPDATE` inside TX covering validation + `UPDATE` + `audit_log` insert | `suppressions_no_remove_complaint_chk`, `suppressions_removed_reason_chk`, `suppressions_removed_reason_non_empty_chk` | Second concurrent removal sees `removed_at IS NOT NULL` → `409 SUPPRESSION_ALREADY_REMOVED` (preserves original `removed_at`/`removed_by`/`removed_reason`). Concurrent complaint supersession marks old row removed (`system:v1:superseded_by:<newId>`), so user removal sees `409` while the new complaint stays active and unremovable |
| **Template send & test-send quota / idempotency** | Simultaneous sends against daily quota or duplicate `Idempotency-Key` | Reuses existing `EmailService` lock order (`send_idempotency` → `send_messages` → `send_usage_daily` → `send_quota_refunds FOR SHARE`) | `send_idempotency` UNIQUE, `send_usage_daily` guard | Existing `EmailService` & `TierService` Lua/DB guarantees preserved untouched |

---

## 11. Error Handling, Logging & Background-Job Behavior

- **Error Handling:** All failures throw `AppError` with bilingual `en`/`ar` messages (`{ code, message, details }`):
  - `404 TEMPLATE_NOT_FOUND`, `404 TEMPLATE_VERSION_NOT_FOUND`, `404 SUPPRESSION_NOT_FOUND`
  - `409 TEMPLATE_NAME_EXISTS`, `409 SUPPRESSION_ALREADY_REMOVED`
  - `403 SUPPRESSION_COMPLAINT_IMMUTABLE` (BR-18), `403 SEND_DOMAIN_NOT_VERIFIED` (BR-19), `403 UNVERIFIED_RECIPIENT_TRIAL` (BR-16), `403 INSUFFICIENT_ROLE`, `403 INSUFFICIENT_SCOPE`
  - `422 VALIDATION_FAILED`, `422 TEMPLATE_NO_CURRENT_VERSION`, `422 TEMPLATE_UNKNOWN_VARIABLE`, `422 TEMPLATE_MISSING_VARIABLES`, `422 RECIPIENT_SUPPRESSED`
  - `429 DAILY_LIMIT_EXCEEDED`, `429 RATE_LIMIT_EXCEEDED`
- **Logging:** Structured `pino` logs for operational/error events without logging rendered HTML, template bodies, variable values, or API keys.
- **Background Jobs:**
  - No new BullMQ queues or repeatable schedules are needed.
  - Template sends and dashboard test sends enqueue on the existing `QUEUE_NAMES.SEND_DELIVERY` (`deliver-email`) queue using rendered `subject`, `html`, and `text` persisted in `EmailPayloadStore` before commit — so in-flight and scheduled messages remain 100% deliverable even if the template or version is later edited or deleted.
  - `SendLogRetentionService` continues deleting only expired `send_messages` / `send_events` / webhook dispatches and **never** deletes `suppressions` rows (§28).

---

## 12. Automated Testing Strategy

### 12.1 Stage 2 Permitted Offline Checks & Mocked Jest Suites
- `npx prisma validate`
- `npm run check:circular` (`0` cycles)
- `npm run lint`
- `npm run typecheck` (reporting any pre-existing unrelated Prisma-client errors if `prisma generate` has not yet run)
- `npm test` (unit + route tests with mocked Prisma/Redis):
  1. **`template.renderer.test.ts`**: default unescaped behavior preserved for platform notifications; `{ escapeHtml: true }` escapes `& < > " '`; `extractTemplateVars` extracts unique placeholders cleanly.
  2. **`template.service.test.ts` & `template.routes.test.ts`**:
     - Create template with version 1 (`currentVersionId = v1.id`), slug normalization, duplicate name → `409`.
     - Add version 2 does **not** replace `currentVersionId` until `PATCH` explicitly changes it; version 1 remains immutable.
     - Two concurrent version saves → versions 2 and 3 (both succeed, retry on `P2002` verified).
     - Undeclared `{{var}}` in `subject`, `html`, or `text` → refused (`422 TEMPLATE_UNKNOWN_VARIABLE`).
     - HTML in variable value (`<script>alert(1)</script>`, `" onclick="..."`, `A & B`) is escaped in `html` and unescaped in `subject`/`text`; CRLF in rendered `subject` → refused (`422`).
     - Preview renders current or explicit `versionId` without side effects, rejects unknown keys (`422`), and allows missing variables as `""`; no current version → `422`.
     - Test send delegates through `EmailService` pipeline (`apiKeyId = null`), enforcing BR-19 unverified domain, BR-16 trial recipients, active suppressions, daily quota, and saving `template_version_id`.
     - Delete clears `current_version_id` and removes template/versions without affecting historical messages; foreign-tenant template/version → `404`.
     - RBAC (`owner`/`developer` allowed; `admin`/`billing`/`member` → `403`), account status (`restricted` allows reads/preview, blocks writes/test-send), and `/v1/templates` (`full` key allowed with `createdBy = null` + `actorApiKeyId` audit; `send_only` → `403`).
  3. **`email.schemas.test.ts`, `email.service.test.ts`, `email.routes.test.ts`, `email.repository.test.ts` & `event.service.test.ts`**:
     - `POST /v1/emails` with `template` (slug) or `templateId` (UUID) + `variables` renders current version, HTML-escapes `html`, saves `send_messages.template_version_id`, and rejects mixing Raw Mode & Template Mode fields.
     - Foreign-tenant template → `404`; template with `current_version_id = null` → `422 TEMPLATE_NO_CURRENT_VERSION`; unknown key → `422 TEMPLATE_UNKNOWN_VARIABLE`; missing referenced variable → `422 TEMPLATE_MISSING_VARIABLES`.
     - `POST /v1/emails/batch` with mixed raw and template items resolves templates in batch and reports per-item rejections cleanly.
     - Active suppression blocks `POST /v1/emails` (`422 RECIPIENT_SUPPRESSED`); after manual removal with a reason, `POST /v1/emails` succeeds.
     - `LogService` / CSV export handles `apiKeyId = null` and `templateVersionId` cleanly.
  4. **`suppression.service.test.ts` & `suppression.routes.test.ts`**:
     - List with `email`, `reason`, `active` filters (omitted `active` returns all rows) and cursor pagination (`limit` cap 100).
     - Manual add (single `{ email }` and batch `{ emails }`): trimmed & lowercased, `reason = 'manual'`, already-active addresses skipped (including concurrent `ER_DUP_ENTRY`), audit recorded.
     - Removal by UUID with written reason sets `removed_at`, `removed_by` (`userId` on dashboard, `null` on `/v1` API key), `removed_reason`, and records `auditService.record(tx, ctx, ...)` (BR-21); missing/blank reason → `422`; already removed → `409`.
     - Complaint removal → refused (`403 SUPPRESSION_COMPLAINT_IMMUTABLE`) and row stays unchanged (BR-18).
     - Removing an active `hard_bounce` that superseded a prior `manual` row leaves no active suppression (no P13c reinstatement).
     - Cross-tenant suppression ID → `404`; Tenant A active suppression does not block Tenant B.
     - RBAC (`owner`/`developer` only) and `/v1/suppressions` (`full` API key only; `send_only` → `403`).

### 12.2 Deferred Real MySQL / Redis Integration Suite (Pre-PR Verification Gate Only)
- `tests/integration/send/templates-suppressions.integration.test.ts` (authored in Stage 2; **NOT executed** until a separately approved Pre-PR Verification Gate applies the migration and runs `prisma generate`):
  - Verifies MySQL `CHECK` enforcement (`email_template_versions_version_no_chk`, `suppressions_no_remove_complaint_chk`, `suppressions_removed_reason_chk`, `suppressions_removed_reason_non_empty_chk`) via negative direct SQL `INSERT`/`UPDATE` statements (including direct `UPDATE suppressions SET removed_at = UTC_TIMESTAMP(3), removed_reason = 'hack' WHERE reason = 'complaint'` and blank `removed_reason = '   '` failing at InnoDB).
  - Verifies real concurrent InnoDB transactions saving two template versions simultaneously produce versions 2 and 3.
  - Verifies `active_email` VIRTUAL generated column allows re-insertion of a new active row (e.g., new `hard_bounce`) after manual removal while preserving the historical removed row forever.
  - Verifies `SHOW CREATE TABLE send_messages` retains all 15 monthly partitions and 3 MVIs after `template_version_id` (`INSTANT`) + nullable `api_key_id` (`COPY`), and confirms deleting a template cascades `email_template_versions` while leaving `send_messages` rows intact.

---

## 13. Documentation Deliverables (Stage 2)

1. `AGENT/features/send-templates-suppressions/IMPLEMENTATION_REPORT.md` — Complete report including all 4 mandatory history sections (Questions & Answers, Problems Encountered & Resolutions, Decisions & Changes History, All Changes & Modifications History).
2. `AGENT/PR/send-templates-suppressions.md` — Standardized 10-section PR description (no links to `IMPLEMENTATION_PLAN.md`).
3. `AGENT/api/testing/send-templates-suppressions-api.md` + updates to `AGENT/api/testing/send-emails-api.md` — Exact HTTP contracts, headers, Zod rules, real response examples, and bilingual error codes.
4. `AGENT/project-context/` updates (`API_ARCHITECTURE.md`, `DATABASE_ARCHITECTURE.md`, `MODULE_DEPENDENCIES.md`, `KNOWN_LIMITATIONS_AND_RISKS.md`).
5. `docs/postman/Mail-Real all team.postman.json` — Targeted, JSON-validated additions in Stage 2 after code completion (preserving all existing team folders and the restored Postman changes).

---

## 14. Implementation Order & Dependencies

*(Begins ONLY after explicit Stage 2 approval.)*

1. **Schema & Migration Sources (Prepared Only):** Update `prisma/schema/send.prisma`, `prisma/schema/identity.prisma`, `prisma/migrations/<timestamp>_send_templates_and_suppression_checks/migration.sql`, `prisma/README.md`, and `src/core/db/tenant-scope.ts`; run `npx prisma validate`.
2. **Shared Infrastructure:** Add bilingual error codes in `src/core/errors/`; extend `src/modules/platform/notifications/template.renderer.ts` + `src/modules/platform/index.ts` + `template.renderer.test.ts`.
3. **Templates Leaf Modules:** Implement `template.render.ts`, `template.schemas.ts`, `template.repository.ts`.
4. **Emails & Logs Integration:** Update `email.schemas.ts`, `email.repository.ts`, `email.service.ts` (template send + batch template resolution + shared `sendTemplateTestEmail`), and `event.service.ts` (nullable `apiKeyId` + `templateVersionId`).
5. **Templates Service / Controller / Routes:** Implement `template.service.ts`, `template.controller.ts`, `template.routes.ts`.
6. **Suppressions Slice:** Implement `suppression.schemas.ts`, `suppression.repository.ts`, `suppression.service.ts`, `suppression.controller.ts`, `suppression.routes.ts`.
7. **Router & Module Exports:** Wire `send.router.ts`, `public-api.router.ts`, and `src/modules/send/index.ts`.
8. **Automated Tests:** Author/update all unit, route, concurrency, and real-DB integration test files; run `npx prisma validate`, `npm run check:circular`, `npm run lint`, `npm run typecheck`, and mocked Jest suites.
9. **Documentation & Postman:** Write `IMPLEMENTATION_REPORT.md`, `AGENT/PR/send-templates-suppressions.md`, API docs, project-context updates, and update/JSON-validate `docs/postman/Mail-Real all team.postman.json`; stop before any DB operations or Git commit/push.

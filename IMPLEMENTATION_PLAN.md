# Implementation Plan — Meetings Recording Sharing, Access Requests & Views

**Feature Folder:** `AGENT/features/meetings-recording-shares/`
**Target Module Folder:** `src/modules/meetings/recording-shares/`
**Stage:** Stage 1 (Review & Planning — Awaiting Explicit Approval)
**Date:** 2026-12-09
**Base Branch Note:** Current working branch is `feat/meetings-cloud-recordings` (`a85ba6b`), which introduces the `recordings` table (`20261214120000_meetings_recordings`) and `src/modules/meetings/recordings/*`. `origin/main` (`8b75f52`) does **not** yet include `feat/meetings-cloud-recordings` (see **Q1** in Section 3).

---

## 1. Scope, Requirements, and Acceptance Criteria

### 1.1 Objective
Implement recording sharing, access-request workflows, viewer playback/download authorization, view/download logging, and share notification emails (`Email 12.3`) for Mail Real cloud meeting recordings (`src/modules/meetings/recording-shares/`), plus the reusable recording-access rule exported from `src/modules/meetings/index.ts` for the upcoming Viewer Accounts feature.

### 1.2 Requirements Coverage
1. **Empty module files:** Populate `src/modules/meetings/recording-shares/` (`recording-share.schemas.ts`, `recording-share.repository.ts`, `recording-share.service.ts`, `recording-share.controller.ts`, `recording-share.routes.ts`, `recording-share.service.test.ts`, plus `recording-share.routes.test.ts`).
2. **Database migration & Prisma schema:** Add `recording_shares`, `recording_views` (`id BIGINT AUTO_INCREMENT`), and `recording_access_requests` matching Schema Lessons and `Schema_Guides/Schema_meetings`, with hand-written SQL constraints documented in `prisma/README.md`:
   - `CHECK` requiring `email IS NOT NULL` when `audience = 'email'` (and `email IS NULL` otherwise).
   - `UNIQUE (recording_id, audience, email)` on `recording_shares`.
   - `VIRTUAL` generated column `pending_key = IF(status = 'pending', CONCAT(recording_id, user_id), NULL)` + `UNIQUE (pending_key)` on `recording_access_requests`.
   - Secondary indexes `(recording_id, created_at)` and `(user_id, created_at)` on `recording_views`.
3. **Owner definition (`FR-REC-12`, `Schema_Guides/Schema_meetings`):** The owner of a recording is `meetings.host_user_id` of the recording's meeting. Only the owner manages shares, reads the views log, and lists/approves/denies access requests.
4. **Owner download (`FR-REC-12`):** The owner can download the MP4 at any time via a short signed URL with `Content-Disposition: attachment` and a `recording_views` row (`action = 'download'`, `share_id = NULL`).
5. **Share management (`FR-REC-13`, `FR-REC-15`, `FR-REC-16`, `FR-REC-17`):**
   - `POST /api/v1/recordings/:id/shares` accepting `{ audience, emails? (required when audience = 'email'), permission? (default 'view'), expiresAt? }`.
   - One row per normalized email (`normalizeEmail`), or one row for `all_attendees` or `all_company`; `shared_by = owner`.
   - Strictly no `"anyone with the link"` / public link option (`FR-REC-15`, `BR-24`).
   - List shares, update permission (`view` | `view_download`) or expiry (`expiresAt`), and instantly revoke (`revoked_at = NOW(3)` effective on the very next request).
6. **Notification email (`FR-REC-19`, Desktop HTML `Email 12.3`):** Post-commit, send Email 12.3 (`recording.shared`) with the recording link (`${FRONTEND_URL}/recordings/:id`), owner's name, meeting title, meeting date, company name, permission label, and optional expiry date; set `recording_shares.notified_at` when sent/enqueued. Audience scope for `all_attendees` / `all_company` is confirmed via **Q2**.
7. **Reusable access rule (`BR-24`, `BR-25`, `FR-VWR-02`):** Export `checkRecordingAccess(recordingId, userId, options?)` (and `linkViewerSharesByEmail(userId, email)`) from `src/modules/meetings/index.ts`:
   - Caller must be an active signed-in user.
   - Owner (`meetings.host_user_id === userId`) is always allowed with `canDownload: true` and `shareId: null`.
   - Otherwise requires an active share (`revoked_at IS NULL` and (`expires_at IS NULL` or `expires_at > now`)) matching:
     - `audience = 'email'` → `share.email === normalizeEmail(user.email)` **and** `user.email_verified_at IS NOT NULL`.
     - `audience = 'all_attendees'` → a `meeting_participants` row for `recording.meeting_id` with `user_id = user.id`.
     - `audience = 'all_company'` → a company user (`user.account_type = 'company'`) belonging to the recording's tenant (`user.tenant_id = meeting.tenant_id`).
   - Reports `canDownload` (`true` for owner or any matching active share with `permission = 'view_download'`).
   - Populates `recording_shares.viewer_user_id` when a user signs in with a verified shared email (and lazily on first access if still `NULL`).
8. **Play and download routes (`FR-REC-18`, `Schema_Guides/Schema_meetings`):**
   - `GET /api/v1/recordings/:id/play` and `GET /api/v1/recordings/:id/download` apply the access rule, mint short signed object-storage URLs (`inline` for play, `attachment` for download; download only when `canDownload === true`), and insert one `recording_views` row (`recording_id`, `share_id`, `user_id`, `action = 'view' | 'download'`).
   - These routes and the access rule explicitly read the recording by `recordings.id` and `users.id` (not by `actor.tenantId`), because viewers have `tenant_id = NULL` and email shares can reach users of other companies (`BR-24`). Document this explicitly in a code comment as the sole cross-tenant read in the module.
9. **Unauthenticated & unauthorized responses (`FR-REC-14`, `UC-03`, Screen `7.4`):**
   - Not signed in → `401 UNAUTHORIZED` (triggers "sign in or create a free viewer account").
   - Signed in but not allowed → `403 RECORDING_ACCESS_DENIED` ("You do not have permission") with request-access metadata (`canRequestAccess`, `hasPendingRequest`) and **zero** recording details (see **Q3**).
10. **Access requests (`UC-03`, `Schema_Guides/Schema_meetings`):**
    - `POST /api/v1/recordings/:id/access-requests` by a signed-in user without access → creates `status = 'pending'`; at most one pending request per `(recording_id, user_id)` (enforced by `pending_key` UNIQUE).
    - Owner lists requests (`GET /api/v1/recordings/:id/access-requests`).
    - Owner approves (`POST /api/v1/recordings/:id/access-requests/:requestId/approve`) → in **one transaction**, sets `status = 'approved'` and inserts/reactivates `recording_shares` (`audience = 'email'`, `email = requester.email`, `viewer_user_id = requester.id`, `permission = 'view'`, `shared_by = owner`), then sends Email 12.3 post-commit and sets `notified_at`.
    - Owner denies (`POST /api/v1/recordings/:id/access-requests/:requestId/deny`) → sets `status = 'denied'`.
11. **Views log (`FR-REC-18`):** `GET /api/v1/recordings/:id/views` (owner only) returns cursor-paginated history of who watched or downloaded and when.
12. **Zero viewer storage impact (`FR-REC-20`):** Watching/downloading never creates Drive files/folders in the viewer's account and never reads or modifies the viewer's storage pools.
13. **Automated tests (Jest):** Cover all 14 required scenarios in Requirement 13 plus validation, RBAC, tenant isolation, concurrency/idempotency, and login backfill.

### 1.3 Acceptance Criteria
1. Only the owner and signed-in accounts matching an active share can play a recording; everyone else gets `401` (unauthenticated) or the no-permission response (`403 RECORDING_ACCESS_DENIED` without recording details).
2. Revoking a share immediately blocks the next `/play` and `/download` request.
3. The owner sees who watched and who downloaded (`GET /views`), and can list, approve, and deny access requests.
4. A shared email address receives Email 12.3 (`recording.shared`) containing the recording link, owner's name, and meeting title, with `notified_at` recorded.

---

## 2. Review Findings & Authoritative References

### 2.1 BRD v1.8 (`AGENT/foundation/brd_extracted.txt`)
- **§10.2 (`FR-REC-12`..`FR-REC-20`):** Owner MP4 download anytime (`FR-REC-12`); link sharing restricted to specific emails, all attendees with accounts, or all company employees (`FR-REC-13`); authenticated Mail Real account required / viewer signup prompt when signed out (`FR-REC-14`); no public links / no "anyone with the link" (`FR-REC-15`); per-share permission `view` (default) vs `view_download` (`FR-REC-16`); optional expiry & instant revoke (`FR-REC-17`); views/downloads log (`FR-REC-18`); notification email with link, owner name, and meeting (`FR-REC-19`); watching never consumes viewer storage (`FR-REC-20`).
- **§10.3 (`FR-VWR-01`..`FR-VWR-04`):** Viewer accounts authenticate with verified external email; email must match the shared email (`FR-VWR-02`); share link opens recording directly after sign-in (`FR-VWR-03`).
- **Business Rules & Decisions:** `BR-24` (authenticated allowed Mail Real account required; no public links), `BR-25` (free viewer sees only recordings shared with their verified email), `D-11` (owner downloads locally; sharing restricted to specified Mail Real accounts), `UC-03` steps 6–7, alternatives (guest → create free viewer account; unauthorized signed-in user → "no permission" + request access), and acceptance criteria.

### 2.2 Schema Lessons & Schema Guides (`AGENT/foundation/schema_lessons.txt`, `prisma/schema/meetings.prisma`, `prisma/README.md`)
- **`recording_shares` (10 columns):** `id (uuid PK)`, `recording_id (FK -> recordings)`, `audience (enum: email | all_attendees | all_company)`, `email (varchar(255) nullable, required when audience='email')`, `viewer_user_id (FK -> users, nullable; populated on sign-in with matching email)`, `permission (enum: view | view_download, default view)`, `expires_at (datetime(3) nullable)`, `revoked_at (datetime(3) nullable)`, `shared_by (FK -> users)`, `notified_at (datetime(3) nullable)`.
- **`recording_views` (6 columns):** `id (bigint auto-increment PK)`, `recording_id (FK -> recordings)`, `share_id (FK -> recording_shares nullable)`, `user_id (FK -> users)`, `action (enum: view | download)`, `created_at (datetime(3))`. Indexes: `(recording_id, created_at)` and `(user_id, created_at)`.
- **`recording_access_requests` (5 columns + 1 VIRTUAL generated column):** `id (uuid PK)`, `recording_id (FK -> recordings)`, `user_id (FK -> users)`, `status (enum: pending | approved | denied, default pending)`, `created_at (datetime(3))`, `pending_key (VARCHAR(72) GENERATED ALWAYS AS (IF(status = 'pending', CONCAT(recording_id, user_id), NULL)) VIRTUAL)` + `UNIQUE (pending_key)`.
- **MySQL 8.0.16+ Error 3823 Findings:**
  - `pending_key` MUST be `VIRTUAL` (not `STORED`) so `recording_id` can safely use `ON DELETE CASCADE` (same pattern as `recordings.active_meeting_id` in `prisma/README.md` §33, `signatures.default_mailbox_id` §10, `mail_migrations.active_mailbox_id` §13).
  - `recording_shares_email_required_chk` references only `audience` and `email` (neither is an FK column), so `recording_id ON DELETE CASCADE` and `viewer_user_id ON DELETE SET NULL` do not trigger MySQL Error 3823.
  - Because MySQL treats `NULL != NULL` inside `UNIQUE (recording_id, audience, email)`, non-email shares (`all_attendees`, `all_company`, where `email IS NULL`) are not deduplicated by that index alone; the service therefore locks the parent `recordings` row `FOR UPDATE` before creating/upserting shares to guarantee at most one row per `(recording_id, 'all_attendees')` and `(recording_id, 'all_company')`.

### 2.3 Desktop HTML Reference (`AGENT/foundation/MailReal-Desktop-Complete.html`)
- **Screen `4.7` (مشاركة تسجيل):** Specific email addresses chips, "All attendees who have accounts", "All employees of company", disabled "Anyone with the link" explaining recordings are never public, radio `View only` / `View and download`, optional expiry date, "Share and send email".
- **Screen `5.4` (التسجيل والمشاهدات):** Lists who the recording is shared with (viewer/email, permission, last viewed + view count, revoke button) plus recording details and `Download MP4` button.
- **Screen `7.4` (ليست لديك صلاحية):** Displays "You do not have permission — this recording is not shared with `<user-email>`. Request access from the recording owner." with `[Request access]` and `[Sign in with another account]` buttons, and zero recording details.
- **Email `12.3` (بريد مشاركة تسجيل):** `"<owner_name> شاركت معك تسجيلًا"` · `"تسجيل «<meeting_title>» بتاريخ <meeting_date> من <company_name>."` · `"صلاحيتك: <permission_label><expiry_clause>. ستحتاج حساب Mail Real بهذا البريد؛ إنشاؤه مجاني."` · CTA `"مشاهدة التسجيل"` (`recording_url`) · `"لم تطلب هذا؟ تجاهل الرسالة."`

### 2.4 Codebase & Continuity Verification
- **Git State Verified:** Active branch `feat/meetings-cloud-recordings` (`a85ba6b`), clean working tree, `origin/main` at `8b75f52` (does not yet have `recordings` migration `20261214120000_meetings_recordings`). Pre-existing 11 stashes untouched.
- **Existing Files Verified:**
  - `src/modules/meetings/recording-shares/` contains 5 empty files (0 bytes) + `recording-share.service.test.ts` (1 `test.todo` placeholder).
  - `src/modules/meetings/recordings/` implements `recordings` start/stop/save/list/detail (`D1-A`..`D7-A`); `recordingRoutes` is mounted at `/api/v1/recordings` behind `requireAuth` (`src/modules/meetings/meetings.router.ts`).
  - `src/modules/storage/sharing/share-link.service.ts` already blocks Drive public share links on `kind = 'recording'` files and anything inside `systemKind = 'recordings'` with `422 DRIVE_SHARE_LINK_RECORDING_FORBIDDEN`, and `src/modules/storage/sharing/access.ts` excludes recordings from Drive internal permission grants (`D10`).
  - `src/modules/storage/drive/recordings.service.ts` already exports `getDriveDownloadUrl(objectKey, fileName, mimeType, expiresInSeconds = 300)`.
  - `src/core/auth/require-auth.ts` attaches `req.ctx.actor` with `userId`, optional `tenantId` (`undefined` for `viewer` accounts), `role`, and `tenantStatus` (defaults to `"active"` when `user.tenant` is `null`, so `requireStatus("read-only")` permits `viewer` accounts cleanly!).
  - `src/modules/identity/auth/auth.deps.ts` + `src/apps/wire-identity-deps.ts` establish the exact composition-root DI pattern so `identity` never imports `meetings` (`madge --circular` stays at `0`).
  - `prisma/seed/platform.seed.ts` has `recording.ready` templates (`email` + `in_app`), but does **not** yet have `recording.shared` (`Email 12.3`).

---

## 3. Confirmed Requirements, Proposed Decisions, and Unresolved Questions

### 3.1 Confirmed Requirements (Fixed by BRD / Schema Guides / Task Description)
- Three new tables: `recording_shares`, `recording_views` (`id BIGINT AUTO_INCREMENT`), `recording_access_requests`, plus hand-written CHECK/UNIQUE/generated `pending_key`/indexes documented in `prisma/README.md`.
- Owner = `meetings.host_user_id`; only the owner manages shares, views the views log, and answers access requests.
- Owner can download MP4 at any time via short signed URL (`Content-Disposition: attachment`) and logs `recording_views (action = 'download', share_id = NULL)`.
- Audiences: `email` (array of emails normalized via `normalizeEmail`, one row per email), `all_attendees`, `all_company`. No public link / no `"anyone with the link"`.
- Permissions: `view` (default) and `view_download`; optional `expiresAt`; instant revoke via `revoked_at = NOW(3)`.
- Single exported access-rule function in `src/modules/meetings/index.ts` checking signed-in user, owner override, active matching share (`email` with verified `email_verified_at IS NOT NULL`, `all_attendees` via `meeting_participants.user_id`, `all_company` via company user of recording's tenant), and `canDownload`.
- Populate `recording_shares.viewer_user_id` when a user signs in with a shared email.
- `GET /api/v1/recordings/:id/play` and `/download` read by `recording.id` + `user.id` (not by `actor.tenantId`), documented with an explicit code comment; insert one `recording_views` row per play/download.
- `POST /api/v1/recordings/:id/access-requests`: one pending request per `(recording_id, user_id)` via `pending_key`; approve transitions `status = 'approved'` + creates `recording_shares (audience='email', permission='view', shared_by=owner)` in **one transaction**, then sends Email 12.3; deny transitions `status = 'denied'`.
- `GET /api/v1/recordings/:id/views`: owner-only cursor-paginated views/downloads log.
- `FR-REC-20`: zero writes to viewer's Drive or storage pools.
- Do not gate recording shares on `tenants.external_sharing_enabled` (that switch governs Drive public external links under `FR-DRV-03/04`, which explicitly excludes recordings).

### 3.2 Unresolved Questions Requiring User Confirmation

| ID | Topic | Why It Matters | Options | Recommendation |
|---|---|---|---|---|
| **Q1** | **Git base branch & feature branch name** | `origin/main` (`8b75f52`) does not yet include `feat/meetings-cloud-recordings` (`a85ba6b`), which defines `recordings` and `src/modules/meetings/recordings/*`. | **A:** Merge `feat/meetings-cloud-recordings` to `main` first, then branch from fetched `origin/main`.<br>**B:** Stack the new feature branch directly on `feat/meetings-cloud-recordings`. | **Option A** (or Option B if intentionally stacking PRs). Please also supply the exact new feature branch name on Stage 1 approval. |
| **Q2** | **Email 12.3 (`recording.shared`) recipients for `all_attendees` and `all_company`** *(explicitly flagged in Req 6)* | Decides whether bulk audiences trigger automated notification emails and whether `notified_at` is set on those rows. | **A:** Send Email 12.3 for `email` **and** `all_attendees` (distinct active attendees with `meeting_participants.user_id IS NOT NULL` and non-null email, excluding owner), setting `notified_at`; do **not** mass-email `all_company` (`notified_at = NULL`, owner copies link).<br>**B:** Send Email 12.3 for `email`, `all_attendees`, **and** `all_company` (all active company users in recording's tenant with email, excluding owner) and set `notified_at`.<br>**C:** Send Email 12.3 **only** for `email` (and approved access requests); leave `notified_at = NULL` for `all_attendees` and `all_company`. | **Option A** — satisfies `FR-REC-19` for named invitees and actual meeting attendees while avoiding unexpected company-wide email blasts on large tenants. |
| **Q3** | **No-permission response & `/play` payload contract** *(explicitly flagged in Req 9 & Screen 7.4)* | Determines exact HTTP status/envelope for Screen 7.4 without leaking recording details, and how the player page receives title/duration/canDownload. | **A:** Non-existent recording ID → `404 NOT_FOUND`. Existing recording where signed-in user has no active share → `403 RECORDING_ACCESS_DENIED` with `{ canRequestAccess: true, hasPendingRequest }` and **zero** recording metadata. View-only user calling `/download` → `403 RECORDING_DOWNLOAD_NOT_ALLOWED` (`canRequestAccess: false`). Allowed `GET /play` returns `{ url, expiresIn, canDownload, recording: { id, meetingTitle, startedAt, durationSeconds, ownerName } }` (keeping `GET /recordings/:id` strictly tenant-scoped per `D6-B`).<br>**B:** Return uniform `403 RECORDING_ACCESS_DENIED` (`{ canRequestAccess: true, hasPendingRequest: false }`) even for nonexistent recording IDs on `/play` and `/download` (note: `POST /access-requests` still returns `404`). | **Option A** — aligns with Screen 7.4, lets frontend distinguish broken link (`404`) vs access-denied (`403` + Request Access button), leaks zero recording metadata, and preserves `D6-B` unchanged. |
| **Q4** | **Owner notification on new access request (`POST /:id/access-requests`)** | Determines whether the owner is proactively notified when someone requests access, or only pulls `GET /:id/access-requests`. | **A:** Send best-effort post-commit `in_app` + `email` notification (`recording.access_requested`) to the owner (with seeded `ar`/`en` templates).<br>**B:** No automatic notification on request creation; owner checks `GET /:id/access-requests`. | **Option A** — improves `UC-03` UX without blocking request creation (isolated `try/catch`). |
| **Q5** | **Recording's owning tenant status during playback/download (BRD §25)** | Clarifies whether viewers lose access if the recording host's company tenant becomes `suspended`/`cancelled`/`deleted`/`blocked`. | **A:** Allow playback/download when the recording's tenant is `trial`, `active`, `past_due`, or `restricted` (`restricted` stays read-only so owner can still download MP4 per `FR-REC-12`); deny when `suspended`, `cancelled`, `deleted`, or `blocked` (`403 RECORDING_UNAVAILABLE` or `404 NOT_FOUND`).<br>**B:** Enforce only the caller's own `requireStatus("read-only")` without checking the recording's tenant status. | **Option A** — consistent with BRD §25, `FR-MTG-12`, and Drive public share links. |
| **Q6** | **Re-sharing an email/audience that already has a row (active, expired, or revoked)** | Because `UNIQUE (recording_id, audience, email)` forbids a second row for the same `(recording_id, 'email', email)`, re-sharing after revoke or expiry must be defined. | **A:** Upsert/reactivate in place under `recordings FOR UPDATE`: clear `revoked_at = NULL`, set new `permission`, `expires_at`, `shared_by = owner`, preserve row `id` (keeping `recording_views.share_id` intact), and re-send Email 12.3 if newly created, reactivated, or never notified (same single-row upsert for `all_attendees`/`all_company`).<br>**B:** Reject with `409 RECORDING_SHARE_EXISTS` if a row already exists. | **Option A** — seamless owner UX on Screen 4.7 and preserves historical `recording_views.share_id` FK integrity under the `UNIQUE` constraint. |

### 3.3 Proposed Technical Defaults (Applied Unless Overridden)
- **Signed URL TTL:** `300` seconds (`5` minutes) for both `/play` (`disposition: "inline"`, `contentType: "video/mp4"`) and `/download` (`disposition: "attachment"`, `fileName`, `contentType: "video/mp4"`), matching `DOWNLOAD_URL_TTL_SECONDS = 300` in Drive (`src/modules/storage/drive/drive.service.ts` and `recordings.service.ts`).
- **Share creation batch cap:** `1..50` unique normalized emails per `POST /api/v1/recordings/:id/shares` request (duplicates within the request are deduplicated; past `expiresAt <= now` rejected with `422 VALIDATION_FAILED`).
- **Multiple active shares precedence:** When a user matches multiple active shares (e.g., `all_company` `view` + `email` `view_download`), `canDownload` is `true` if **any** active matching share grants `view_download`; logged `share_id` picks the most specific qualifying share (`email` > `all_attendees` > `all_company`, and a `view_download` share for download actions).
- **Revoke idempotency:** `DELETE /api/v1/recordings/:id/shares/:shareId` on an already-revoked share returns `200` idempotently (preserving original `revoked_at`).
- **Share list enrichment (Screen 5.4):** `GET /api/v1/recordings/:id/shares` includes aggregated `viewCount`, `downloadCount`, and `lastViewedAt` per share (computed via `LEFT JOIN` / `GROUP BY` on `recording_views`).
- **Same-tenant non-owner vs cross-tenant on management endpoints:** Cross-tenant IDs always return `404 NOT_FOUND`; same-tenant user who is not `meetings.host_user_id` returns `403 FORBIDDEN` (matching `startRecording`/`stopRecording` in `recording.service.ts`).
- **Requester email verification guard on `POST /access-requests`:** Reject with `403 EMAIL_NOT_VERIFIED` if the signed-in caller has `email IS NULL` or `email_verified_at IS NULL` (since approval creates an `audience = 'email'` share which requires a verified email).
- **Raw SQL repository (`Prisma.sql`):** `recording-share.repository.ts` uses parameterized `$queryRaw` / `$executeRaw` (matching `recording.repository.ts`), so Stage 2 offline `typecheck`, `build`, and Jest suites succeed without running `prisma generate`.

---

## 4. Existing Functionality & Components to Reuse

- **`src/core/auth/require-auth.ts` (`requireAuth`):** Enforces signed-in active session (`401 UNAUTHORIZED` / `SESSION_EXPIRED` when missing/invalid, rejects `pre_domain` sessions with `403`, defaults `tenantStatus = "active"` for `viewer` accounts with `tenantId = undefined`).
- **`src/core/auth/require-status.ts` (`requireStatus`):** Enforces BRD §25 (`"full"` for share mutations & access-request decisions; `"read-only"` for list/views/play/download/request-access).
- **`src/core/http/validate.ts` (`validate`) & `src/core/http/rate-limit.ts` (`rateLimitByUser`):** Strict Zod validation middleware and Redis per-user rate limiting (for `POST /access-requests`).
- **`src/core/utils/email.ts` (`normalizeEmail`):** Canonical email trimming, lowercasing, and RFC format validation.
- **`src/core/db/transaction.ts` (`withTransaction`) & `src/core/db/client.ts` (`db`):** Transaction wrapper and Prisma client.
- **`src/core/errors/app-error.ts`, `error-codes.ts`, `messages.{ar,en}.ts`:** Unified `{ code, message, details }` bilingual error catalog.
- **`src/modules/storage/index.ts` & `src/modules/storage/drive/recordings.service.ts`:** Extend with `getRecordingFileDescriptor(tenantId, fileId)` and `getRecordingSignedUrl(objectKey, fileName, mimeType, disposition, expiresInSeconds = 300)` backed by `objectStorage.getDownloadUrl`.
- **`src/modules/identity/index.ts` (`recordAudit`, `identity.public.ts`):** Reuse `recordAudit`; add small read-only public helpers (`findUserAccessProfileById`, `findUserSummariesByIdsGlobal`, `findTenantNameAndStatusById`, `findActiveCompanyUsersForTenant`) so `meetings` never queries `users`/`tenants` outside `identity`'s public boundary (or uses minimal approved helpers consistent with `meetings`).
- **`src/modules/identity/auth/auth.deps.ts` & `src/apps/wire-identity-deps.ts`:** Reuse the exact composition-root DI pattern to hook post-login `linkViewerSharesByEmail(userId, email)` with **zero** circular dependencies.
- **`src/modules/platform/index.ts` (`notify`):** Enqueues Email 12.3 (`recording.shared`) and optional `recording.access_requested` through the `notifications` BullMQ queue (`Architecture §13`).

---

## 5. Files & Modules to Create or Modify

### 5.1 New / Populated Files (Recording Shares Sub-Module)
- `src/modules/meetings/recording-shares/recording-share.schemas.ts` — Zod schemas (all `.strict()`) for params (`id`, `shareId`, `requestId`), `createRecordingShareSchema` (discriminated / `.superRefine` validating `audience`, `emails[]`, `permission`, `expiresAt`, rejecting any public audience), `updateRecordingShareSchema` (`permission?`, `expiresAt?`, at least one field), `listRecordingViewsQuerySchema`, `listAccessRequestsQuerySchema`, and base64url cursor codecs for views (`createdAt + BigInt id`) and access requests (`createdAt + uuid id`).
- `src/modules/meetings/recording-shares/recording-share.repository.ts` — Parameterized `Prisma.sql` repository (`RecordingShareRepository` interface + `PrismaRecordingShareRepository`) covering:
  - Recording + meeting lookup by `id` (explicitly commented cross-tenant read for watch/play/download/access-rule/access-request only) and tenant-scoped recording lookup/lock (`FOR UPDATE`) for owner management.
  - `recording_shares` CRUD, upsert/reactivation, list with view/download stats, active-share lookup, `markNotified`, and `linkViewerByEmail`.
  - `meeting_participants` attendee check (`hasUserAttendedMeeting`) and distinct attendee `user_id` list (for `all_attendees` notifications).
  - `recording_views` insert and cursor-paginated list (`ORDER BY created_at DESC, id DESC`).
  - `recording_access_requests` insert, pending check, owner list, `FOR UPDATE` lock, and conditional status transitions (`pending -> approved | denied`).
- `src/modules/meetings/recording-shares/recording-share.service.ts` — `RecordingShareService` (with injectable `deps` for clean unit tests) implementing:
  - `checkRecordingAccess(recordingId, userId, options?)` (exported through `meetings/index.ts`).
  - `linkViewerSharesByEmail(userId, email)` (exported through `meetings/index.ts`).
  - `createShares`, `listShares`, `updateShare`, `revokeShare`.
  - `playRecording`, `downloadRecording`.
  - `listViews`.
  - `requestAccess`, `listAccessRequests`, `approveAccessRequest`, `denyAccessRequest`.
  - Post-commit Email 12.3 dispatch + `notified_at` update.
- `src/modules/meetings/recording-shares/recording-share.controller.ts` — Thin Express controllers delegating to `recordingShareService`.
- `src/modules/meetings/recording-shares/recording-share.routes.ts` — Express router mounted under `/api/v1/recordings` with `requireStatus`, `rateLimitByUser` (on `POST /:id/access-requests`), `validate`, and controllers.
- `src/modules/meetings/recording-shares/recording-share.service.test.ts` — Comprehensive Jest unit + concurrency tests covering all Requirement 13 scenarios and edge cases.
- `src/modules/meetings/recording-shares/recording-share.routes.test.ts` — Supertest HTTP route tests covering `401`, `403`, `404`, `409`, `422` (`.strict()` unknown fields, public-link rejection), status guards, and exact response shapes.

### 5.2 Modified Files
- `prisma/schema/meetings.prisma` — Add enums `RecordingShareAudience`, `RecordingSharePermission`, `RecordingViewAction`, `RecordingAccessRequestStatus` and models `RecordingShare`, `RecordingView`, `RecordingAccessRequest` + relations on `Recording`.
- `prisma/schema/identity.prisma` — Add inverse relations on `User` (`recordingSharesViewer`, `recordingSharesShared`, `recordingViews`, `recordingAccessRequests`).
- `prisma/migrations/20261215120000_meetings_recording_shares/migration.sql` — Hand-written additive migration (PREPARED ONLY — NOT APPLIED).
- `prisma/README.md` — Add §34 documenting `recording_shares`, `recording_views`, `recording_access_requests`, CHECK, UNIQUE, VIRTUAL `pending_key`, indexes, and MySQL Error 3823 rationale.
- `prisma/seed/platform.seed.ts` — Add bilingual (`ar` + `en`) `recording.shared` (Email 12.3) notification template (and `recording.access_requested` if **Q4 Option A** is confirmed).
- `src/core/db/tenant-scope.ts` — Register `"RecordingShare"`, `"RecordingView"`, `"RecordingAccessRequest"` in `PLATFORM_GLOBAL_MODELS` with explanatory comment.
- `src/core/errors/error-codes.ts`, `messages.ar.ts`, `messages.en.ts` — Add localized error codes:
  - `RECORDING_ACCESS_DENIED` (`403`)
  - `RECORDING_DOWNLOAD_NOT_ALLOWED` (`403`)
  - `RECORDING_NOT_READY` (`409`)
  - `RECORDING_FILE_UNAVAILABLE` (`404`)
  - `RECORDING_SHARE_NOT_FOUND` (`404`)
  - `RECORDING_SHARE_REVOKED` (`409`)
  - `RECORDING_ACCESS_ALREADY_GRANTED` (`409`)
  - `RECORDING_ACCESS_REQUEST_ALREADY_PENDING` (`409`)
  - `RECORDING_ACCESS_REQUEST_NOT_FOUND` (`404`)
  - `RECORDING_ACCESS_REQUEST_NOT_PENDING` (`409`)
- `src/modules/meetings/meetings.router.ts` — Mount `recordingShareRoutes` under `/recordings` behind `requireAuth`.
- `src/modules/meetings/index.ts` — Export `checkRecordingAccess`, `linkViewerSharesByEmail`, `recordingShareService`, `RecordingShareService`, and DTO/access types.
- `src/modules/storage/drive/recordings.service.ts` & `src/modules/storage/index.ts` — Export `getRecordingFileDescriptor` and `getRecordingSignedUrl`.
- `src/modules/identity/identity.public.ts` & `src/modules/identity/index.ts` — Export read-only lookup helpers (`findUserAccessProfileById`, `findUserSummariesByIdsGlobal`, `findTenantBasicInfoById`, `findActiveCompanyUsersForTenant`).
- `src/modules/identity/auth/auth.deps.ts`, `src/modules/identity/auth/auth.service.ts`, `src/apps/wire-identity-deps.ts` — Add optional `onUserSignedInWithVerifiedEmail?: (userId: string, email: string) => Promise<void>` hook on `AuthRecordingShareDeps` (invoked best-effort in `createSessionForUser` and `verifyEmail` when `user.email && user.emailVerifiedAt`), wired in `src/apps/wire-identity-deps.ts` to `linkViewerSharesByEmail` from `src/modules/meetings/index.ts`.
- `tests/setup/test-db.ts` — Add `recording_access_requests`, `recording_views`, `recording_shares` (before `recordings`) to `cleanDatabase()`.

---

## 6. Integrations and Dependencies

- **Acyclic Dependency Graph (`npm run check:circular` = `0` cycles):**
  - `meetings/recording-shares` → `storage/index.ts` (file descriptor + signed URL), `identity/index.ts` (read-only user/tenant helpers + `recordAudit`), `platform/index.ts` (`notify`), `core/*`.
  - `identity/auth` NEVER imports `meetings`. `src/apps/wire-identity-deps.ts` (composition root) connects `identity/auth`'s optional sign-in callback to `meetings.linkViewerSharesByEmail`.
  - `src/modules/meetings/index.ts` exports `checkRecordingAccess` for the future Viewer Accounts module without creating any reverse dependency.
- **Object Storage (`Architecture §14`):** Uses `objectStorage.getDownloadUrl(objectKey, 300, { disposition, fileName, contentType: "video/mp4" })` via `storage/index.ts`. Works identically with `LocalObjectStorage` (`/dev/storage/...`) and `S3ObjectStorage` (presigned S3 URLs).
- **Notifications Queue (`Architecture §13`):** Uses `notify()` from `src/modules/platform/index.ts`, creating a `notifications` row and enqueuing onto BullMQ `notifications` queue (strictly post-commit, isolated `try/catch`).
- **No new npm packages required.**

---

## 7. Database and Prisma Schema Changes

### 7.1 Prisma Models (`prisma/schema/meetings.prisma`)
- Enums:
  - `RecordingShareAudience { email, all_attendees, all_company }`
  - `RecordingSharePermission { view, view_download }`
  - `RecordingViewAction { view, download }`
  - `RecordingAccessRequestStatus { pending, approved, denied }`
- `model RecordingShare` (`@@map("recording_shares")`):
  - Exact 10 Schema Lessons columns (`id`, `recordingId`, `audience`, `email`, `viewerUserId`, `permission`, `expiresAt`, `revokedAt`, `sharedBy`, `notifiedAt`).
  - `@@unique([recordingId, audience, email], map: "recording_shares_recording_audience_email_uq")`
  - Indexes: `recording_shares_email_idx (email)`, `recording_shares_viewer_user_id_idx (viewer_user_id)`, `recording_shares_shared_by_idx (shared_by)`.
- `model RecordingView` (`@@map("recording_views")`):
  - Exact 6 Schema Lessons columns (`id BigInt @id @default(autoincrement())`, `recordingId`, `shareId?`, `userId`, `action`, `createdAt`).
  - Indexes: `recording_views_recording_id_created_at_idx (recording_id, created_at)`, `recording_views_user_id_created_at_idx (user_id, created_at)`, `recording_views_share_id_idx (share_id)`.
- `model RecordingAccessRequest` (`@@map("recording_access_requests")`):
  - Exact 5 Schema Lessons columns (`id`, `recordingId`, `userId`, `status`, `createdAt`) + mapped read-only VIRTUAL generated column `pendingKey String? @unique(map: "recording_access_requests_one_pending_uq") @map("pending_key") @db.VarChar(72)` (NEVER written from app code).
  - Indexes: `recording_access_requests_recording_status_created_idx (recording_id, status, created_at)`, `recording_access_requests_user_id_idx (user_id)`.

### 7.2 Hand-Written Migration SQL (`prisma/migrations/20261215120000_meetings_recording_shares/migration.sql` — PREPARED ONLY)
- `DEFAULT CHARACTER SET utf8mb4 COLLATE utf8mb4_0900_ai_ci`, `InnoDB`, MySQL `8.0.16+`.
- `recording_shares`:
  - `CONSTRAINT recording_shares_email_required_chk CHECK ((audience = 'email' AND email IS NOT NULL) OR (audience <> 'email' AND email IS NULL))`
  - `UNIQUE INDEX recording_shares_recording_audience_email_uq (recording_id, audience, email)`
  - FKs: `recording_id -> recordings(id) ON DELETE CASCADE ON UPDATE RESTRICT`, `viewer_user_id -> users(id) ON DELETE SET NULL ON UPDATE RESTRICT`, `shared_by -> users(id) ON DELETE RESTRICT ON UPDATE RESTRICT`.
- `recording_views`:
  - `id BIGINT NOT NULL AUTO_INCREMENT PRIMARY KEY`
  - `INDEX recording_views_recording_id_created_at_idx (recording_id, created_at)`
  - `INDEX recording_views_user_id_created_at_idx (user_id, created_at)`
  - `INDEX recording_views_share_id_idx (share_id)`
  - FKs: `recording_id -> recordings(id) ON DELETE CASCADE ON UPDATE RESTRICT`, `share_id -> recording_shares(id) ON DELETE SET NULL ON UPDATE RESTRICT`, `user_id -> users(id) ON DELETE RESTRICT ON UPDATE RESTRICT`.
- `recording_access_requests`:
  - `pending_key VARCHAR(72) GENERATED ALWAYS AS (IF(status = 'pending', CONCAT(recording_id, user_id), NULL)) VIRTUAL`
  - `UNIQUE INDEX recording_access_requests_one_pending_uq (pending_key)`
  - FKs: `recording_id -> recordings(id) ON DELETE CASCADE ON UPDATE RESTRICT`, `user_id -> users(id) ON DELETE RESTRICT ON UPDATE RESTRICT`.
- **Stage 2 Restriction:** Migration SQL and Prisma schema files are **prepared only** in Stage 2; `prisma migrate deploy`, `prisma generate`, and `npm run db:seed` will NOT be executed without explicit Pre-PR Verification Gate approval.

---

## 8. API Endpoints and Validation Changes

All endpoints are mounted under `/api/v1/recordings` behind `requireAuth` (unauthenticated requests always get `401 UNAUTHORIZED`; no public/unauthenticated route exists).

| Method | Full Path | Guards | Actor Allowed | Purpose |
|---|---|---|---|---|
| `POST` | `/api/v1/recordings/:id/shares` | `requireAuth`, `requireStatus("full")`, `validate` | Recording owner (`meetings.host_user_id`) | Create/reactivate shares (`email` / `all_attendees` / `all_company`), send Email 12.3 post-commit |
| `GET` | `/api/v1/recordings/:id/shares` | `requireAuth`, `requireStatus("read-only")`, `validate` | Recording owner | List shares for recording (with view/download counts & last viewed timestamp for Screen 5.4) |
| `PATCH` | `/api/v1/recordings/:id/shares/:shareId` | `requireAuth`, `requireStatus("full")`, `validate` | Recording owner | Change `permission` (`view` \| `view_download`) and/or `expiresAt` (`datetime \| null`) on active share |
| `DELETE` | `/api/v1/recordings/:id/shares/:shareId` | `requireAuth`, `requireStatus("full")`, `validate` | Recording owner | Instantly revoke share (`revoked_at = NOW(3)`) |
| `GET` | `/api/v1/recordings/:id/play` | `requireAuth`, `requireStatus("read-only")`, `validate` | Owner or active matching share (incl. `viewer` & cross-company users) | Apply `checkRecordingAccess`, mint short `inline` signed MP4 URL, insert `recording_views (action='view')` |
| `GET` | `/api/v1/recordings/:id/download` | `requireAuth`, `requireStatus("read-only")`, `validate` | Owner or active matching `view_download` share | Apply `checkRecordingAccess`, mint short `attachment` signed MP4 URL, insert `recording_views (action='download')` |
| `GET` | `/api/v1/recordings/:id/views` | `requireAuth`, `requireStatus("read-only")`, `validate` | Recording owner | Cursor-paginated views/downloads log (`?action=view\|download&limit=20&cursor=...`) |
| `POST` | `/api/v1/recordings/:id/access-requests` | `requireAuth`, `requireStatus("read-only")`, `rateLimitByUser`, `validate` | Any signed-in verified user without access | Create `pending` access request (max 1 pending per recording+user) |
| `GET` | `/api/v1/recordings/:id/access-requests` | `requireAuth`, `requireStatus("read-only")`, `validate` | Recording owner | List access requests (`?status=pending\|approved\|denied&limit=20&cursor=...`) |
| `POST` | `/api/v1/recordings/:id/access-requests/:requestId/approve` | `requireAuth`, `requireStatus("full")`, `validate` | Recording owner | Atomically approve request + create/reactivate `email` `view` share, then send Email 12.3 post-commit |
| `POST` | `/api/v1/recordings/:id/access-requests/:requestId/deny` | `requireAuth`, `requireStatus("full")`, `validate` | Recording owner | Transition pending request to `denied` |

### Validation Rules (Zod `.strict()`)
- `audience`: strictly `z.enum(["email", "all_attendees", "all_company"])` — any other value (e.g., `"public"`, `"anyone"`) fails with `422 VALIDATION_FAILED`.
- `emails`: required non-empty array (`1..50` valid emails) when `audience === "email"`, normalized via `normalizeEmail()` and deduplicated; forbidden (`undefined`) when `audience !== "email"`.
- `permission`: optional `z.enum(["view", "view_download"]).default("view")`.
- `expiresAt`: optional nullable ISO-8601 datetime with offset; when non-null, must be strictly in the future (`> now`, else `422 VALIDATION_FAILED`).
- `updateRecordingShareSchema`: `{ permission?, expiresAt? }` `.strict()` with `.refine` requiring at least one field.
- All UUID route params validated via `z.string().uuid()`. Unknown body/query/param keys rejected with `422 VALIDATION_FAILED`.

---

## 9. Authentication, Authorization, Security, and Tenant Isolation

- **No Public Access (`BR-24`, `FR-REC-14`, `FR-REC-15`):** Every route requires `requireAuth` (active non-revoked `full` session, active non-disabled/non-deleted user). No unauthenticated `/recordings/*` route exists, `audience` enum excludes public links, and Drive `share_links` already rejects recordings with `422 DRIVE_SHARE_LINK_RECORDING_FORBIDDEN`.
- **Owner-Only Management Isolation:** All share management, views log, and access-request management routes resolve the recording through `meetings.tenant_id = actor.tenantId` first (cross-tenant → `404 NOT_FOUND`), then assert `meetings.host_user_id === actor.userId` (same-tenant non-host → `403 FORBIDDEN`). Viewers (`tenantId = undefined`) fail closed on management routes.
- **Explicit Cross-Tenant Watch Read (Sole Exception in Module):** `checkRecordingAccess`, `/play`, `/download`, and `POST /access-requests` look up the recording by `recordings.id` and evaluate the caller by `req.ctx.actor.userId` (never trusting client-supplied `userId`, `email`, or `tenantId`), with a prominent code comment citing `Schema_Guides/Schema_meetings` and `BR-24`.
- **Verified Email Requirement (`FR-VWR-02`, `BR-25`):** Email-audience shares NEVER grant access unless `user.email_verified_at IS NOT NULL` and `normalizeEmail(user.email) === share.email`. Login backfill (`linkViewerSharesByEmail`) also runs strictly for verified emails only.
- **Zero Recording Leakage on Denial (`Screen 7.4`, Req 9):** Unauthorized `/play` and `/download` responses never return meeting title, owner name, company name, duration, file ID, or attendee list. Permission is verified **before** checking `status === 'ready'` or Drive file availability.
- **Signed URL Hygiene:** Short 5-minute presigned URLs are returned directly in the response and never written to `audit_log`, `notifications`, or application logs.
- **Audit Trail (`BR-21`):** Record `audit_log` entries inside the committing transaction for `recording.shared`, `recording.share_updated`, `recording.share_revoked`, `recording.access_request_approved`, and `recording.access_request_denied`.
- **Rate Limiting:** Apply `rateLimitByUser` (e.g., 10 requests / 15 minutes per user, dedicated Redis prefix `rec-access-req`) on `POST /api/v1/recordings/:id/access-requests` to prevent access-request spam.

---

## 10. Concurrency Risks, Invariants, Locking, Constraints, and Retry Strategy

| Operation | Shared Resource & Invariant | Race Condition | Locking & DB Constraint Protection | Retry / Idempotency |
|---|---|---|---|---|
| **Create / reactivate shares (`POST /shares`)** | `recording_shares`: unique `(recording_id, audience, email)` and at most 1 row per `all_attendees` / `all_company`. | Concurrent `POST /shares` for overlapping emails or duplicate `all_attendees`/`all_company` rows (where MySQL `UNIQUE` allows multiple `NULL` emails). | Lock `recordings` row `FOR UPDATE` first inside `withTransaction`; process email targets sorted lexicographically by normalized email; DB `UNIQUE (recording_id, audience, email)` + `CHECK` as final guard. | Safe to retry (idempotent upsert under lock). Post-commit email only sent for newly created/reactivated/unnotified rows. |
| **Update / revoke share (`PATCH` / `DELETE`)** | `recording_shares`: cannot mutate a revoked share; revocation takes effect immediately on next play/download. | Concurrent `PATCH` + `DELETE` or double `DELETE`. | Lock `recordings` (`FOR UPDATE`) → `recording_shares` (`FOR UPDATE`). `PATCH` fails with `409 RECORDING_SHARE_REVOKED` if `revoked_at IS NOT NULL`. `DELETE` uses `revoked_at = COALESCE(revoked_at, NOW(3))`. | `DELETE` is idempotent (`200`). `PATCH` is idempotent on identical values. |
| **Request access (`POST /access-requests`)** | `recording_access_requests`: at most one `pending` request per `(recording_id, user_id)`. | Parallel double-clicks submitting two `pending` requests simultaneously. | `VIRTUAL` generated `pending_key = IF(status='pending', CONCAT(recording_id, user_id), NULL)` + `UNIQUE (pending_key)`. Map `P2002` / MySQL `1062` to `409 RECORDING_ACCESS_REQUEST_ALREADY_PENDING`. | Non-duplicating; second concurrent request cleanly returns `409`. |
| **Approve / deny request (`POST /approve`, `/deny`)** | `recording_access_requests` + `recording_shares`: atomic transition `pending -> approved` + share creation in **one transaction**; no double-approve or approve-after-deny. | Concurrent approve + deny or double-approve by owner. | Consistent lock order: `recordings` (`FOR UPDATE`) → `recording_access_requests` (`FOR UPDATE`). Conditional `UPDATE ... WHERE id = ? AND recording_id = ? AND status = 'pending'` must affect 1 row (else `409 RECORDING_ACCESS_REQUEST_NOT_PENDING`), followed by share upsert/insert and `audit_log` in the same TX. | Never double-transitions or double-emails. |
| **Play / download vs revoke** | Instant revoke (`FR-REC-17`): revoked share must not mint URLs on subsequent requests. | Share revoked concurrently with `/play` or `/download`. | Fresh DB read of `recording_shares` on every `/play` and `/download` (zero caching); short 300s URL TTL. | Read-only + append-only `recording_views` insert. |
| **Login `viewer_user_id` backfill** | `recording_shares.viewer_user_id` populated once user signs in with verified email. | Concurrent logins across two devices. | Conditional `UPDATE recording_shares SET viewer_user_id = ? WHERE audience = 'email' AND email = ? AND viewer_user_id IS NULL`. | Fully idempotent (`0` or `N` rows updated, no lock conflict with share management). |

**Global Lock Order Compliance (`L1` → `L8`):** This module never acquires locks on `L1..L8` tables (`domains`, `storage_pools`, `distribution_groups`, `mailboxes`, `users`, `*_state`). All recording-share write transactions follow the strict sub-order `recordings` → `recording_access_requests` → `recording_shares`.

---

## 11. Error Handling, Logging, and Background-Job Behavior

- **Error Handling:** All domain errors use `AppError` with registered codes in `error-codes.ts` and bilingual `messages.ar.ts` / `messages.en.ts`. Unexpected errors bubble to the central `errorHandler`.
- **Logging:** Structured Pino logs include only `requestId`, `recordingId`, `shareId`, `requestId`, `action`, `audience` — never presigned URLs, auth cookies, or raw email body content.
- **Post-Commit Notifications (`Architecture §13`):**
  - Email 12.3 (`recording.shared`) is dispatched strictly **after** the DB transaction commits via `notify(ctx, { templateKey: "recording.shared", channel: "email", to, userId?, tenantId, locale, vars })` inside an isolated `try/catch` per recipient.
  - When `notify()` succeeds (`result?.queued === true`), update `recording_shares.notified_at = NOW(3)` (best-effort `try/catch` so a transient notification/DB hiccup never rolls back an already-committed share or approved request).
  - Because `notify()` writes a `notifications` row and enqueues onto BullMQ `notifications`, retries and backoff (`5` attempts, exponential backoff) are handled automatically by the existing `processNotificationJob` worker without adding a new queue.

---

## 12. Automated Testing Strategy

### 12.1 Unit & Service Tests (`src/modules/meetings/recording-shares/recording-share.service.test.ts`)
Must explicitly cover every scenario in Requirement 13 plus concurrency & edge cases:
1. Share by email (case-insensitive / trimmed via `normalizeEmail`) → that verified user can play; `recording_views` row created with `action = 'view'` and matching `share_id`.
2. Another email → refused (`403 RECORDING_ACCESS_DENIED`, no recording details leaked).
3. Same shared email, but `email_verified_at = NULL` → refused (`403 RECORDING_ACCESS_DENIED`).
4. Revoked share (`DELETE /shares/:shareId`) → refused on the very next `/play` and `/download` request.
5. Expired share (`expires_at <= now`) → refused; future `expires_at > now` → allowed.
6. View-only share (`permission = 'view'`, default) → `/play` allowed, `/download` refused (`403 RECORDING_DOWNLOAD_NOT_ALLOWED`).
7. `view_download` share → both `/play` and `/download` (`Content-Disposition: attachment`) allowed; one `recording_views` row per play and per download.
8. Owner (`meetings.host_user_id`) → `/play` and `/download` (`attachment`) always allowed even without shares; logs `recording_views` with `share_id = NULL`.
9. `all_company` → active company colleague of the recording's tenant can play; user of another tenant and `viewer` account (`tenant_id = NULL`) cannot.
10. `all_attendees` → user with a `meeting_participants` row (`user_id = user.id`) can play; non-attendee cannot.
11. Access requests:
    - Request by unauthorized user → creates `pending` row.
    - Second pending request by same user for same recording → refused (`409 RECORDING_ACCESS_REQUEST_ALREADY_PENDING`, including simulated DB `P2002` / `1062` race!).
    - Approve → single transaction sets `approved` + inserts `email`/`view` share + sends Email 12.3 post-commit + sets `notified_at` → requester can now play (and cannot download).
    - Deny → sets `denied` → requester still refused on `/play`.
    - Concurrent approve/deny race → second call returns `409 RECORDING_ACCESS_REQUEST_NOT_PENDING`.
12. `viewer_user_id` linking: signing in with a verified shared email calls `linkViewerSharesByEmail` and updates `viewer_user_id`; unverified email does not link.
13. Email 12.3 (`recording.shared`) sent post-commit with recording link, owner's name, meeting title, and sets `notified_at`.
14. `FR-REC-20`: playing/downloading never calls any Drive write/create or storage pool mutation.
15. Owner-only enforcement: non-host in same tenant gets `403`, cross-tenant gets `404` on shares, views, and access-request management.
16. Views log cursor pagination (`GET /views` with `action` filter & `nextCursor`).
17. Multiple active shares precedence (`all_company` `view` + `email` `view_download` → `canDownload: true`).

### 12.2 Route Tests (`src/modules/meetings/recording-shares/recording-share.routes.test.ts`)
- Unauthenticated requests to `/play`, `/download`, `/shares`, `/views`, `/access-requests` → `401 UNAUTHORIZED`.
- `POST /shares` with `audience: "public"` / `"anyone"` / unknown fields → `422 VALIDATION_FAILED` (confirming no route can create a public link).
- `POST /shares` with `audience: "email"` missing `emails`, or `audience: "all_company"` with `emails` supplied → `422 VALIDATION_FAILED`.
- Account status guards (`restricted` allows `read-only` play/download/list/views, blocks `full` share writes; `suspended`/`cancelled` blocked).
- Exact HTTP status codes (`201`, `200`, `401`, `403`, `404`, `409`, `422`) and bilingual error envelopes (`Accept-Language: ar` / `en`).

### 12.3 Regression & Static Checks (Permitted in Stage 2)
- `npx prisma validate`
- `npm run check:circular` (must report `0` cycles)
- `npm run typecheck`
- `npm run lint`
- `npm run build`
- `npm test -- src/modules/meetings/recording-shares/ src/modules/meetings/recordings/ src/modules/identity/auth/auth.service.test.ts src/modules/storage/drive/recordings.service.test.ts prisma/seed/platform.seed.test.ts`
- **Blocked in Stage 2 (Requires Separate Pre-PR Verification Gate):** `npx prisma migrate deploy`, `npx prisma generate`, `npm run db:seed`, and live MySQL/Redis integration tests verifying real MySQL `CHECK`, `UNIQUE`, and `VIRTUAL pending_key` constraints.

---

## 13. Documentation Deliverables (Stage 2)
- `AGENT/features/meetings-recording-shares/IMPLEMENTATION_REPORT.md` (including all 4 mandatory history sections: Questions & Answers, Problems Encountered & Resolutions, Decisions & Changes History, All Changes & Modifications History).
- `AGENT/PR/meetings-recording-shares.md` (strict 10-section PR description template; no link to `IMPLEMENTATION_PLAN.md`).
- `AGENT/features/meetings-recording-shares/HANDOFF.md` (updated 12-section handoff with verified facts).
- `prisma/README.md` (§34 custom constraints & generated columns).
- `docs/postman/Mail-Real all team.postman.json` (add the new Recording Shares, Play/Download, Views Log, and Access Request endpoints under the Meetings / Cloud Recordings folder; validate cleanly with `JSON.parse`).
- `AGENT/project-context/{API_ARCHITECTURE.md,DATABASE_ARCHITECTURE.md,MODULE_DEPENDENCIES.md,AUTHENTICATION_AND_SECURITY.md,NOTIFICATIONS.md}` (targeted updates reflecting new endpoints, tables, DI hook, and `recording.shared` template).

---

## 14. Implementation Order and Dependencies

1. **Stage 1 Approval + Branch Setup:** Receive explicit Stage 1 approval, decisions **Q1–Q6**, and exact feature branch name; create feature branch per Pre-Implementation Git Workflow.
2. **Schema, Migration & Core Foundations (Prepared Only):**
   - Update `prisma/schema/meetings.prisma`, `prisma/schema/identity.prisma`, `prisma/migrations/20261215120000_meetings_recording_shares/migration.sql`, `prisma/README.md` §34, `src/core/db/tenant-scope.ts`, `tests/setup/test-db.ts`.
   - Add error codes + bilingual messages (`error-codes.ts`, `messages.ar.ts`, `messages.en.ts`).
   - Add `recording.shared` (Email 12.3) (+ optional `recording.access_requested` per **Q4**) in `prisma/seed/platform.seed.ts`.
3. **Cross-Module Public Helpers (Acyclic):**
   - `src/modules/storage/drive/recordings.service.ts` + `src/modules/storage/index.ts` (`getRecordingFileDescriptor`, `getRecordingSignedUrl`).
   - `src/modules/identity/identity.public.ts` + `src/modules/identity/index.ts` (read-only user/tenant lookup helpers).
   - `src/modules/identity/auth/auth.deps.ts` + `src/modules/identity/auth/auth.service.ts` (optional verified-email sign-in hook).
4. **Recording Shares Module Implementation:**
   - `recording-share.schemas.ts` → `recording-share.repository.ts` → `recording-share.service.ts` → `recording-share.controller.ts` → `recording-share.routes.ts`.
   - Wire routes in `src/modules/meetings/meetings.router.ts`, exports in `src/modules/meetings/index.ts`, and login callback in `src/apps/wire-identity-deps.ts`.
5. **Automated Tests & Offline Verification:**
   - Implement `recording-share.service.test.ts` and `recording-share.routes.test.ts`, update `platform.seed.test.ts` if needed.
   - Run `npx prisma validate`, `npm run check:circular`, `npm run typecheck`, `npm run lint`, `npm run build`, and targeted Jest suites.
6. **Documentation & Postman Updates:**
   - Update `docs/postman/Mail-Real all team.postman.json` + JSON validation.
   - Update `AGENT/project-context/*.md`, write `AGENT/PR/meetings-recording-shares.md`, `AGENT/features/meetings-recording-shares/IMPLEMENTATION_REPORT.md`, and `AGENT/features/meetings-recording-shares/HANDOFF.md`.
   - Stop before any Git commit, push, or database operation.

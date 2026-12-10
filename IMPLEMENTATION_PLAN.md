# Implementation Plan — Meetings Recording Sharing, Access Requests & Views

**Feature Folder:** `AGENT/features/meetings-recording-shares/`
**Target Module Folder:** `src/modules/meetings/recording-shares/`
**Intended Feature Branch:** `feat/meetings-recording-shares`
**Stage:** Stage 1 (Revised Plan — Pending Explicit User Approval)
**Last Updated:** 2026-12-10
**Upstream Prerequisite (`Q1-A`):** `feat/meetings-cloud-recordings` (`a85ba6b`, adds `recordings` table & `src/modules/meetings/recordings/*`) must first be merged into `main` (verified currently **NOT merged**: local `origin/main` is `8b75f52`). Once merged and Stage 1 is explicitly approved, fetch updated `origin/main` and create `feat/meetings-recording-shares` from fetched `origin/main`. Upstream recording eligibility, storage-estimation, quota, and recording-duration policies are strictly preserved untouched.

---

## 1. Scope, Requirements, Exclusions, and Acceptance Criteria

### 1.1 Objective
Implement cloud meeting recording sharing, viewer playback/download authorization, authorized URL-issuance view/download logging, access requests (request/list/approve/deny), Email 12.3 (`recording.shared`), and owner access-request notifications (`recording.access_requested`) in `src/modules/meetings/recording-shares/`, plus the reusable access-rule function exported from `src/modules/meetings/index.ts` for the upcoming Viewer Accounts feature.

### 1.2 In-Scope Requirements
1. **Module files:** Populate `src/modules/meetings/recording-shares/` (`recording-share.schemas.ts`, `recording-share.repository.ts`, `recording-share.service.ts`, `recording-share.controller.ts`, `recording-share.routes.ts`, `recording-share.service.test.ts`, plus `recording-share.routes.test.ts`).
2. **Database migration & Prisma schema (Prepared Only in Stage 2):** Add `recording_shares`, `recording_views` (`id BIGINT AUTO_INCREMENT`), and `recording_access_requests` matching Schema Lessons and `Schema_Guides/Schema_meetings` (no additional notification-tracking table), with hand-written SQL constraints documented in `prisma/README.md`:
   - `CHECK` requiring `email IS NOT NULL` when `audience = 'email'` (and `email IS NULL` otherwise).
   - `UNIQUE (recording_id, audience, email)` on `recording_shares`.
   - `VIRTUAL` generated column `pending_key = IF(status = 'pending', CONCAT(recording_id, user_id), NULL)` + `UNIQUE (pending_key)` on `recording_access_requests`.
   - Secondary indexes `(recording_id, created_at)` and `(user_id, created_at)` on `recording_views`.
   - Foreign-key delete rules (`RQ-4-A`): `ON DELETE RESTRICT` on `recording_shares.shared_by`, `recording_views.user_id`, and `recording_access_requests.user_id`; `ON DELETE SET NULL` on nullable `recording_shares.viewer_user_id` and `recording_views.share_id`; `ON DELETE CASCADE` on `recording_id`.
3. **Owner definition (`FR-REC-12`, `Schema_Guides/Schema_meetings`):** The owner of a recording is `meetings.host_user_id` of the recording's meeting. Only the owner manages shares, reads the views log, and lists/approves/denies access requests.
4. **Owner download (`FR-REC-12`):** The recording owner is always authorized without requiring a share, subject to account, tenant, and recording availability checks, to download the MP4 via a short signed URL (`300s`) with `Content-Disposition: attachment` and a `recording_views` row (`action = 'download'`, `share_id = NULL`).
5. **Share management (`FR-REC-13`, `FR-REC-15`, `FR-REC-16`, `FR-REC-17`, `Q6-A`):**
   - `POST /api/v1/recordings/:id/shares` accepting `{ audience, emails? (required when audience = 'email'), permission? (default 'view'), expiresAt? }` in **one atomic database transaction** (all items succeed or entire TX rolls back).
   - Deterministic HTTP status: `201 Created` when every requested item was newly created; `200 OK` when at least one requested item already existed and was updated/reactivated (even if other items were newly created).
   - Normalize (`normalizeEmail`) and deduplicate duplicate emails within the same request; enforce DB `UNIQUE (recording_id, audience, email)` + `R1 recordings FOR UPDATE` lock.
   - Re-sharing an existing or previously revoked target upserts/reactivates in place under `R1 recordings FOR UPDATE` preserving row `id`.
   - Strictly no `"anyone with the link"` / public link option (`FR-REC-15`, `BR-24`).
   - List shares (`GET`), update `permission` and/or `expiresAt` (`PATCH`, with tri-state expiry semantics: omitted = unchanged, explicit `null` = remove expiry, non-null = set/update expiry), and revoke (`DELETE`, setting `revoked_at = NOW(3)` blocking all subsequent authorization requests; previously issued 300s signed URLs expire naturally per `RQ-5-A`).
6. **Email 12.3 (`FR-REC-19`, `Q2-A`, `RQ-2-A`, `RQ-3-A`, `RQ-6-A`, `RQ-7-A`):**
   - Send Email 12.3 (`recording.shared`) **only** when an eligible share (`audience = 'email'` or eligible non-kicked `all_attendees` excluding owner) transitions via:
     1. **New share creation** (`POST /shares` or `approve`) → `dedupeKey: recording-shared:${share.id}:${normalizedEmail}`.
     2. **Revoked-share reactivation** (`revoked_at IS NOT NULL` pre-mutation; takes precedence over expired) → `dedupeKey: recording-shared:${share.id}:re:${prevRevokedAt.toISOString()}:${normalizedEmail}`.
     3. **Expired-share reactivation** (`revoked_at IS NULL && expires_at IS NOT NULL && expires_at <= now` pre-mutation, per amended `RQ-6-A` & `RQ-7-A`) → `dedupeKey: recording-shared:${share.id}:exp:${prevExpiresAt.toISOString()}:${normalizedEmail}` (built strictly from pre-mutation `prevExpiresAt`).
   - Never mass-email for `all_company` (`notified_at = NULL`).
   - Do **not** resend Email 12.3 on updates to an already-active share, repeated `POST /shares` / `PATCH /shares/:shareId` against an already-active share, or access-request approval when an already-active share already exists. Do **not** introduce a separate approval-confirmation email.
   - `recording_shares.notified_at` is strictly an aggregate indicator that `notify()` confirmed queueing for at least one notification message — **not** proof that all intended recipients were queued, nor proof of email delivery or read.
   - **Best-effort notification delivery (`RQ-6-A`, amended by `RQ-7-A`):** Covers new-share creation, revoked-share reactivation, and expired-share reactivation using the existing notification infrastructure (`attempts: 5` = **5 total processing attempts: 1 initial attempt + up to 4 retries**, with existing exponential backoff). Do not add a resend endpoint, new tables, columns, queues, or notification-recovery mechanisms. Enqueue failures or terminal `failed` notifications are not automatically retried by this feature; this limitation affects notification delivery only and never revokes, rolls back, or alters an already-created share or approved access request.
7. **Reusable access rule (`BR-24`, `BR-25`, `FR-VWR-02`, `Q5-A`, `RQ-1-A`, `RQ-2-A`):** Export `checkRecordingAccess(recordingId, userId, options?)` (and `linkViewerSharesByEmail(userId, email)`) from `src/modules/meetings/index.ts`:
   - Caller must be an active, non-deleted signed-in user (`status = 'active' AND deleted_at IS NULL`); owning tenant status must be `trial | active | past_due | restricted` (`suspended | cancelled | deleted | blocked` denied); caller's own account status restrictions are also enforced.
   - **The recording owner is always authorized without requiring a share, subject to account, tenant, and recording availability checks** (`canDownload: true`, `shareId: null`).
   - Otherwise requires an active share (`revoked_at IS NULL` and (`expires_at IS NULL` or `expires_at > now`)) matching:
     - `audience = 'email'` → `share.email === normalizeEmail(user.email)` **and** `user.email_verified_at IS NOT NULL`.
     - `audience = 'all_attendees'` → user attended the meeting and was never kicked (`EXISTS (meeting_participants WHERE meeting_id = m.id AND user_id = u.id)` AND `NOT EXISTS (meeting_participants WHERE meeting_id = m.id AND user_id = u.id AND kicked_at IS NOT NULL)` — `RQ-2-A`).
     - `audience = 'all_company'` → dynamic membership: active, non-deleted company user (`user.account_type = 'company'`, `user.status = 'active'`, `user.deleted_at IS NULL`) of the recording's tenant (`user.tenant_id = meeting.tenant_id` — `RQ-1-A`).
   - **Multi-share evaluation & action-bound `share_id` selection (`Rev-9`):** For non-owner callers, `checkRecordingAccess` evaluates **all** matching active shares across audiences (never stopping at the first DB row):
     - `canDownload` is `true` iff at least one matching active share has `permission = 'view_download'` (or the caller is the authorized owner).
     - `downloadShareId` is selected deterministically **only** from matching active shares with `permission = 'view_download'` (`'email' > 'all_attendees' > 'all_company'`, tie-broken by `id ASC`); a `view`-only share is **never** selected as `downloadShareId` (`null` when `canDownload === false` or for owner).
     - `viewShareId` is selected deterministically from all matching active shares (`'email' > 'all_attendees' > 'all_company'`, tie-broken by `id ASC`; `null` for owner).
   - Populates `recording_shares.viewer_user_id` when a user signs in with a verified shared email (and lazily on first access if still `NULL`).
8. **Play and download routes (`FR-REC-18`, `Schema_Guides/Schema_meetings`, `Q3-A`, `RQ-5-A`, `Rev-9`):**
   - `GET /api/v1/recordings/:id/play` and `GET /api/v1/recordings/:id/download` follow strict failure-safe ordering: authorize first → verify playable recording & non-trashed Drive file descriptor → mint short (`300s`) signed object-storage URL (`inline` for play, `attachment` for download; download only when `canDownload === true`) → insert one `recording_views` row (`recording_id`, `share_id = access.viewShareId` for `action = 'view'` or `share_id = access.downloadShareId` for `action = 'download'`, `user_id`, `action`) → return URL.
   - When multiple active shares coexist (e.g., `email` with `view` + `all_company` with `view_download`), `/download` is authorized via the `view_download` share and logs `recording_views.share_id = all_company_share_id` — never the `view`-only share ID or an arbitrary first DB row.
   - Only the explicitly allowlisted repository methods in §6.2 / §9.3 perform cross-tenant reads (`recordings.id` + `users.id`), with code comments citing `BR-24` and `Schema_Guides/Schema_meetings`.
   - Keep `GET /api/v1/recordings` and `GET /api/v1/recordings/:id` strictly tenant-scoped per upstream `D6-B`.
9. **Unauthenticated & unauthorized responses (`FR-REC-14`, `UC-03`, Screen `7.4`, `Q3-A`):**
   - Not signed in → `401 UNAUTHORIZED` (no recording metadata).
   - Nonexistent recording ID → `404 NOT_FOUND`.
   - Existing recording where signed-in user has no active share → `403 RECORDING_ACCESS_DENIED` with `{ canRequestAccess: true, hasPendingRequest }` and **zero** recording metadata.
   - View-only viewer calling `/download` → `403 RECORDING_DOWNLOAD_NOT_ALLOWED`.
10. **Access requests (`UC-03`, `Schema_Guides/Schema_meetings`, `Q4-A`, `Q6-A`, `Rev-8`):**
    - `POST /api/v1/recordings/:id/access-requests`:
      - If the caller already has access (either via an active applicable share OR as the recording owner) → return `409 RECORDING_ACCESS_ALREADY_GRANTED` (no request created, no duplicate pending request, no owner notification, no share side effect).
      - Otherwise (signed-in verified user without access) → inserts `status = 'pending'` (max 1 pending per `(recording_id, user_id)` via `pending_key`), then dispatches best-effort post-commit `in_app` + `email` notification (`recording.access_requested`) to the owner.
    - Owner lists requests (`GET /api/v1/recordings/:id/access-requests`).
    - Owner approves (`POST /api/v1/recordings/:id/access-requests/:requestId/approve`) → in **one transaction** (`R1 → R2 → R3`), sets `status = 'approved'`, captures one `now` timestamp plus pre-mutation `prevRevokedAt` and `prevExpiresAt` on any locked existing `email` share, and classifies its state **before** mutating (`none | active | expired | revoked`, with `revoked` taking precedence over `expired`):
      - `none` → insert new `email` share (`permission = 'view'`, `expires_at = NULL`, `revoked_at = NULL`, `viewer_user_id = requester.id`, `shared_by = owner`).
      - `revoked` (`revoked_at IS NOT NULL`) or `expired` (`revoked_at IS NULL AND expires_at IS NOT NULL AND expires_at <= now`) → reactivate existing row in place preserving `id`, setting `revoked_at = NULL`, `expires_at = NULL`, `permission = 'view'` (per `Schema_Guides/Schema_meetings` & Requirement 10 — **does NOT automatically retain prior `view_download`**), `viewer_user_id = requester.id`, `shared_by = owner`.
      - `active` (`revoked_at IS NULL AND (expires_at IS NULL OR expires_at > now)`) → preserve existing row `id`, retain `existing.permission` (including `view_download`) and `existing.expires_at`, and backfill `viewer_user_id` if `NULL`.
      - Post-commit Email 12.3 is queued according to the classified transition (`none` → new-share key; `revoked` → `:re:${prevRevokedAt.toISOString()}:` key; `expired` → `:exp:${prevExpiresAt.toISOString()}:` key per amended `RQ-6-A` & `RQ-7-A`); never sent when pre-mutation state was `active`.
    - Owner denies (`POST /api/v1/recordings/:id/access-requests/:requestId/deny`) → sets `status = 'denied'`.
11. **Views log (`FR-REC-18`):** `GET /api/v1/recordings/:id/views` (owner only) returns cursor-paginated history of authorized playback/download URL-issuance events (`id` serialized as string, never JS `bigint` or `Number`, cursor IDs encoded/decoded as strings).
12. **Zero viewer storage impact (`FR-REC-20`):** Watching/downloading never creates Drive files/folders in the viewer's account and never reads or modifies the viewer's storage pools.
13. **Automated tests (Jest):** Cover all Requirement 13 scenarios, all 12 review points, all confirmed `Q1–Q6`, `RQ-1–RQ-7`, and Stage 1 revision rules, clearly separating offline Jest tests from the separately approved Pre-PR Verification Gate.

### 1.3 Explicit Scope Exclusions (Out of Scope)
- **Desktop Screen `7.3` (التسجيلات المشتركة معي)** and the **Shared With Me** list/view (`GET /api/v1/recordings/shared-with-me` or viewer dashboard listing) are **explicitly out of scope** for this task (belong to the separate **Viewer Accounts** feature, which will import `checkRecordingAccess` from `src/modules/meetings/index.ts`).
- **Desktop Screen `7.2` Viewer Account signup endpoints** (`FR-VWR-01`, `FR-VWR-07`) and **12-month unused viewer cleanup job** (`FR-VWR-08`) belong to the separate Viewer Accounts / Maintenance tasks.
- **Separate approval-confirmation email template** (approval uses Email 12.3 only when creating a new share or reactivating a revoked or expired share per `RQ-6-A` / `RQ-7-A`).
- **Notification resend endpoint, new notification-tracking tables/columns/queues, or notification-recovery mechanisms** (`RQ-6-A` — reuses existing `notifications` table + `notify()` + BullMQ `notifications` queue only; see §2.3).
- **Client-side playback watch-time / completion telemetry** (Point 4: `recording_views` logs authorized URL issuances only).
- **Backend video streaming proxy** for zero-window signed-URL revocation (`RQ-5-A`).
- **Upstream `feat/meetings-cloud-recordings` policy changes** (eligibility, storage estimation, quota accounting, recording duration limits remain untouched).

### 1.4 Acceptance Criteria
1. Only the authorized recording owner (subject to account, tenant, and recording availability checks) and signed-in accounts matching an active share (with permitted owning-tenant status and active caller status) can play a recording; unauthenticated callers get `401`, nonexistent IDs get `404`, and unauthorized signed-in users get `403 RECORDING_ACCESS_DENIED` with zero recording details.
2. Revoking a share immediately blocks the next `/play` and `/download` request (while any previously minted 300s signed URL expires naturally per `RQ-5-A`).
3. The owner sees authorized view/download URL-issuance events (`GET /views`, with string-serialized BigInt IDs and cursors) and can list, approve (atomically creating/reactivating an email share), and deny access requests.
4. Eligible shared email recipients, approved access requesters (when a share is newly created or reactivated from revoked or expired per `RQ-6-A` / `RQ-7-A`), and eligible non-kicked `all_attendees` (`Q2-A`, `RQ-2-A`) have Email 12.3 (`recording.shared`) enqueued containing `${FRONTEND_URL}/recordings/:id`, owner's name, and meeting title, with `notified_at` recording that at least one notification was confirmed queued (`RQ-3-A`).

---

## 2. Review Findings & Authoritative Source References

### 2.1 Authoritative Documents Inspected
- **BRD v1.8 (`AGENT/foundation/brd_extracted.txt`):**
  - `§10.2` (`FR-REC-12`..`FR-REC-20`), `§10.3` (`FR-VWR-01`..`FR-VWR-09`), `§14.3`, `§25`, `§26`, `§28`, `BR-12`, `BR-24`, `BR-25`, `D-11`, `UC-03` steps 6–7, alternatives & acceptance.
- **Schema Lessons (`AGENT/foundation/schema_lessons.txt`):**
  - `users` (`account_type = 'viewer'`, `FR-VWR-08`, lines 435–441), `meeting_participants` (lines 2980–3003), `recordings` (lines 3104–3162), `recording_shares` (10 columns, lines 3164–3221), `recording_views` (6 columns, lines 3223–3257), `recording_access_requests` (5 columns, lines 3259–3288).
- **Backend Architecture (`AGENT/foundation/architecture.txt`) & Project Context (`AGENT/project-context/*.md`):**
  - `§5`, `§10`, `§11`, `§13`, `§14`; `MODULE_DEPENDENCIES.md`, `AUTHENTICATION_AND_SECURITY.md`, `API_ARCHITECTURE.md`, `DATABASE_ARCHITECTURE.md`.
- **Desktop HTML (`AGENT/foundation/MailReal-Desktop-Complete.html`):**
  - In-scope: Screen `4.7`, Screen `5.4`, Screen `7.1`, Screen `7.4`, Email `12.3`.
  - Explicitly out of scope: Screen `7.2` (viewer signup), Screen `7.3` (Shared With Me list/view).

### 2.2 Repository Source Files Inspected
- **Git & Prisma:** `prisma/schema/{meetings,identity,platform,storage,mail,billing,catalog,send}.prisma`, `prisma/migrations/20261214120000_meetings_recordings/migration.sql`, `prisma/README.md`, `prisma/seed/platform.seed.ts`, `tests/setup/test-db.ts`.
- **Meetings & Recordings (Upstream):** `src/modules/meetings/{index,meetings.router,meetings.events,meetings.jobs}.ts`, `src/modules/meetings/recordings/{recording.routes,recording.controller,recording.service,recording.repository,recording.schemas,recording.routes.test}.ts`, `src/modules/meetings/participants/{participant.service,participant.repository}.ts`, `src/modules/meetings/waiting-room/waiting-room.service.ts`, `src/modules/meetings/public/public-meeting.controller.ts`, `src/modules/meetings/recording-shares/*`, `AGENT/features/meetings-recordings/HANDOFF.md`.
- **Storage & Object Storage:** `src/modules/storage/{index,drive/recordings.service,drive/drive.service,drive/drive.repository,drive/drive-purge.service,sharing/share-link.service,sharing/share-link.schemas}.ts`, `src/integrations/object-storage/{object-storage.interface,local.storage,s3.storage}.ts`.
- **Identity, Auth, Notifications, Queue & Core:** `src/config/constants.ts`, `src/core/auth/{require-auth,require-status,permissions}.ts`, `src/core/context/ctx.ts`, `src/core/db/tenant-scope.ts`, `src/core/errors/{error-codes,messages.en,messages.ar}.ts`, `src/core/events/events.ts`, `src/core/queue/queues.ts`, `src/core/utils/{email,dates}.ts`, `src/modules/identity/{index,identity.router,identity.public,auth/auth.routes,auth/auth.deps,auth/auth.service,users/user.service,tenants/tenant-status.service}.ts`, `src/modules/billing/billing.jobs.ts`, `src/modules/mail/mail.deletion.jobs.ts`, `src/modules/platform/notifications/{notification.service,notification.jobs,notification.tx-helpers}.ts`, `src/apps/{api,worker,wire-identity-deps}.ts`, `eslint.config.js`.

### 2.3 Verified Findings on Notification Infrastructure & Recipient Retry Behavior (`RQ-3-A`, `RQ-6-A`)

Direct inspection of `src/modules/platform/notifications/notification.service.ts`, `notification.jobs.ts`, `src/core/queue/queues.ts`, `src/config/constants.ts`, and `src/apps/worker.ts` establishes the exact runtime behavior of `notify()` and BullMQ retries:

1. **Per-Recipient Records, Jobs, and Retry Granularity (NOT Whole-Fan-Out):**
   - `notify()` accepts a single recipient (`to`/`userId`), creates **one independent `notifications` row** (`status = 'queued'`, `dedupe_key = SHA-256("email:" + rawKey)`), and enqueues **one independent BullMQ job** onto `queues.notifications` (`jobId: "notification-${row.id}"`, `attempts: 5` — meaning **5 total processing attempts: 1 initial attempt + up to 4 retries** — with exponential backoff `1000ms` base per `queues.ts` L24–28 & `constants.ts` L69–70).
   - For multi-recipient shares (`audience = 'email'` with N emails, or `audience = 'all_attendees'` with M eligible non-host attendees), the service fans out post-commit by invoking `notify()` once per recipient with that recipient's distinct `dedupeKey`.
   - Therefore, once enqueued, **BullMQ delivery retries occur strictly per recipient** — never at the whole-fan-out level.
   - A successful `notify()` queue operation (`{ queued: true }`) confirms only that the job was enqueued; it does **not** prove that the email was delivered.

2. **What Happens When Some Recipients Succeed and Others Fail:**
   - **Case A — Enqueue succeeds for all, worker delivery fails for Recipient B while Recipient A succeeds:**
     - Recipient A's job finishes (`notifications.status = 'sent'`, `sent_at` set); Recipient A is **never** retried.
     - Recipient B's job resets `notifications.status = 'queued'` (attempts 1..4) and rethrows so BullMQ retries **only Recipient B** (across **5 total processing attempts: 1 initial attempt + up to 4 retries**, with exponential backoff: 1s, 2s, 4s, 8s).
     - If attempt 5 still fails (`notification.jobs.ts` L262–272), Recipient B's row transitions to terminal `notifications.status = 'failed'` (`failure_reason` saved) and automatic processing stops.
   - **Case B — Partial fan-out when enqueue fails for Recipient B (e.g., Redis blip during `queues.notifications.add`, `notification.service.ts` L310–331) while Recipient A enqueues OK:**
     - `notify()` catches the Redis error, marks Recipient B's row `status = 'failed'` (`failure_reason = 'enqueue_failed'`), and returns `{ notificationId, queued: false }`.
     - Recipient A's job still runs normally. Partial fan-out is therefore possible: some recipients may be queued successfully while others fail to enqueue.
     - **Verified infrastructure limitation (`RQ-6-A`):** Notifications that fail to enqueue or reach terminal `notifications.status = 'failed'` are **not** automatically recovered or retried by this feature (no background sweeper exists for `status = 'failed'`, and no resend endpoint, new tables, columns, queues, or recovery mechanisms are added). Moreover, **existing BullMQ failed-job replay** (e.g., `POST /admin/v1/infrastructure/queues/notifications/failed/:jobId/retry`) **must not be described or relied on as a recovery mechanism unless the notification record is also transitioned back to a processable (`status = 'queued'`) state**, because `processNotificationJob` (`notification.jobs.ts` L149) immediately returns as a no-op whenever `notification.status !== 'queued'`.
   - **Case C — Stale worker crash (`status = 'sending'`):**
     - `sweepStaleNotifications()` (`notification.jobs.ts` L330–355, run on `maintenance` queue) marks stale rows `status = 'failed'` (`failure_reason = 'delivery_unconfirmed'`) and does **not** re-enqueue them.
   - **Non-impact on committed sharing state (`RQ-6-A`):** Enqueue failures, partial fan-out, and terminal `failed` notifications affect notification delivery only. They must **never** revoke, roll back, or otherwise change an already-created recording share or approved access request.

3. **Whether a Retry Can Resend an Email to a Recipient Who Already Received It:**
   - **Across different recipients:** No — per-recipient jobs and per-recipient `dedupeKey` mean retrying Recipient B never resends to Recipient A.
   - **For the same recipient:**
     - Normal BullMQ retry after SMTP error before provider acceptance: no duplicate.
     - **Possible duplicate edge case 1 (provider timeout after acceptance / post-send crash):** If `emailSender.send()` actually delivered to the remote server before throwing a timeout error, or if the worker crashed after `emailSender.send()` succeeded and before `status = 'sent'` persisted (leading `sweepStaleNotifications` to mark `delivery_unconfirmed` and a later `notify()` reclaim to re-enqueue), that single recipient can receive a duplicate email.
     - **Possible duplicate edge case 2 (`RQ-3-A` / `RQ-7-A` reactivation `UPDATE notified_at` failure):** If `notify()` succeeds during a revoked (`:re:${prevRevokedAt.toISOString()}:`) or expired (`:exp:${prevExpiresAt.toISOString()}:`) reactivation, then `UPDATE recording_shares SET notified_at = NOW(3)` fails (leaving `notified_at` stale while the share is now active), the pre-mutation `prevRevokedAt`/`prevExpiresAt` is no longer on the row; however, because the approved Email 12.3 rules strictly forbid resending on repeated `POST /shares` or `PATCH` against an already-active share, a repeated call will NOT trigger a resend (only a subsequent revoke or expiry + reactivation would).

4. **Whether `recording_shares.notified_at` Can Accurately Represent the Resulting State:**
   - **No.** Because `recording_shares` has a single scalar `notified_at` column (and no per-recipient tracking table is added per `RQ-3-A` / `RQ-6-A`), `recording_shares.notified_at` remains strictly an **aggregate indicator that at least one notification was successfully queued**.
   - It does **not** prove: (a) that all intended recipients were queued (partial fan-out is possible), (b) that any email was delivered (`status = 'sent'`), (c) whether any recipient exhausted all 5 total processing attempts (1 initial attempt + up to 4 retries) and reached terminal `status = 'failed'`, or (d) that any recipient read the email.
   - Per confirmed **`RQ-6-A` (amended by `RQ-7-A`)**, this feature sends Email 12.3 on new share creation, revoked-share reactivation, and expired-share reactivation, accepting best-effort notification delivery on the existing infrastructure (`attempts: 5` = 5 total processing attempts: 1 initial attempt + up to 4 retries) without adding a resend endpoint, new tables, columns, queues, or recovery mechanisms.

---

## 3. Confirmed Decisions, 12-Point Resolution Matrix, and Unresolved Questions (None)

### 3.1 Confirmed User Decisions (Preserved Without Silent Changes)

| ID | Confirmed Decision | Concrete Implementation & Documentation Impact |
|---|---|---|
| **Q1-A** | Wait until `feat/meetings-cloud-recordings` is merged into `main`, then fetch updated `origin/main` and create feature branch **`feat/meetings-recording-shares`** from updated `origin/main`. | Verified currently **not merged** (`origin/main = 8b75f52`). Do not create branch before upstream merge and explicit Stage 1 approval. Preserve upstream recording policies untouched. |
| **Q2-A** | Send Email 12.3 (`recording.shared`) for `audience = 'email'`, approved access requests (when creating a new share or reactivating a revoked or expired share per `RQ-6-A` / `RQ-7-A`), and eligible non-kicked `all_attendees` (excluding owner); **never** mass-email `all_company` (`notified_at = NULL`). | Unified non-kicked attendance + verified-email rules (`RQ-2-A`), keeping notification delivery strictly separate from authorization. |
| **Q3-A** | Nonexistent recording → `404 NOT_FOUND`; existing recording without access → `403 RECORDING_ACCESS_DENIED` (`{ canRequestAccess: true, hasPendingRequest }`, zero recording metadata); view-only `/download` → `403 RECORDING_DOWNLOAD_NOT_ALLOWED`; allowed `/play` → `{ url, expiresIn: 300, canDownload, recording: { id, meetingTitle, startedAt, durationSeconds, ownerName } }`. | `GET /api/v1/recordings` and `GET /api/v1/recordings/:id` remain strictly tenant-scoped per upstream `D6-B`. |
| **Q4-A** | Post-commit best-effort `in_app` + `email` notification (`recording.access_requested`) to recording owner on `POST /:id/access-requests` (only when a new pending request is actually created). | Reuses `notify()` in isolated `try/catch` (never rolls back committed request) with deterministic `dedupeKey: "recording-access-request:${request.id}"`. Never sent on `409 RECORDING_ACCESS_ALREADY_GRANTED`. |
| **Q5-A** | Allow playback/download when recording-owning tenant is `trial`, `active`, `past_due`, or `restricted`; deny when `suspended`, `cancelled`, `deleted`, or `blocked`. Also enforce caller's own `requireStatus("read-only")` and active/non-deleted user status. | Enforced inside `checkRecordingAccess` (including for the recording owner) AND via route middleware. |
| **Q6-A** | Re-sharing an existing, revoked, or expired target (and approving an access request with an existing email share) reactivates/upserts in place under `R1 recordings FOR UPDATE`, preserving row `id` (`recording_views.share_id` intact) and applying `Rev-8` state-classification rules. | Never rejects a previously revoked or expired share due to `UNIQUE (recording_id, audience, email)`. Same single-row upsert for `all_attendees` and `all_company` under `R1 recordings FOR UPDATE`. |
| **RQ-1-A** | `all_company` membership is **dynamic** at access time (newly active company employees gain access; disabled or soft-deleted users lose access immediately). | Matches Schema Lessons 1-row `all_company` structure. |
| **RQ-2-A** | Exclude kicked attendees (`meeting_participants.kicked_at IS NOT NULL`) from both `all_attendees` access and Email 12.3 notifications. | SQL enforces `EXISTS (mp.meeting_id = m.id AND mp.user_id = u.id)` AND `NOT EXISTS (mp.meeting_id = m.id AND mp.user_id = u.id AND mp.kicked_at IS NOT NULL)`, `DISTINCT mp.user_id`, excluding `m.host_user_id` for Email 12.3. |
| **RQ-3-A** | Keep existing schema (no new table). Set `recording_shares.notified_at = NOW(3)` as an **aggregate indicator** that `notify()` confirmed queueing (`{ queued: true }`) for at least one notification — NOT proof that all intended recipients were queued, nor proof of delivery or read. Three distinct deterministic dedupe keys: (1) new share `recording-shared:${share.id}:${normalizedEmail}`; (2) revoked reactivation `recording-shared:${share.id}:re:${prevRevokedAt.toISOString()}:${normalizedEmail}`; (3) expired reactivation `recording-shared:${share.id}:exp:${prevExpiresAt.toISOString()}:${normalizedEmail}` (amended by `RQ-7-A`). | Send Email 12.3 **only** on newly created share, revoked-share reactivation, or expired-share reactivation (never on updates to an already-active share, repeated `POST`/`PATCH` against an already-active share, or a separate approval-confirmation event). |
| **RQ-4-A** | Keep `ON DELETE RESTRICT` on `recording_shares.shared_by`, `recording_views.user_id`, and `recording_access_requests.user_id`; use `ON DELETE SET NULL` on nullable `recording_shares.viewer_user_id`. | Document that future `FR-VWR-08` viewer cleanup must soft-delete/anonymize `users` or archive/delete child rows before hard-deleting `users`. |
| **RQ-5-A** | Accept the **300-second** signed-URL residual exposure window after revocation (matching Drive TTL). | Document explicitly that revocation blocks subsequent URL issuances immediately, but cannot invalidate an already-issued signed URL before expiry. |
| **RQ-6-A** *(Amended by `RQ-7-A`)* | Use existing notification infrastructure and accept **best-effort notification delivery** via BullMQ `attempts: 5` (**5 total processing attempts: 1 initial attempt + up to 4 retries**, existing exponential backoff) for **new share creation, revoked-share reactivation, and expired-share reactivation** (including access-request approvals that create or reactivate a revoked or expired eligible email share). Do not add a resend endpoint, new tables, columns, queues, or notification-recovery mechanisms. | Preserve existing share ID on reactivate/upsert; never send Email 12.3 for already-active shares, ordinary active-share edits, or repeated `POST`/`PATCH`; enqueue failures or terminal `notifications.status = 'failed'` rows are not automatically retried or recovered by this feature and never revoke, roll back, or alter an already-created share or approved access request; BullMQ failed-job replay is NOT a recovery mechanism unless the notification row is also transitioned back to `queued`. |
| **RQ-7-A** *(Resolved — Option A approved by user)* | **Send Email 12.3 when an existing expired share is reactivated** (`revoked_at IS NULL && expires_at IS NOT NULL && expires_at <= now` at the transaction `now` timestamp; revoked state always takes precedence over expired), using exact deterministic dedupe key `recording-shared:${share.id}:exp:${prevExpiresAt.toISOString()}:${normalizedEmail}` built from pre-mutation `prevExpiresAt`. | Explicitly amends `RQ-6-A` to include expired-share reactivation as a notification-triggering transition; captures `prevExpiresAt` and `prevRevokedAt` BEFORE mutating the share row; never reuses new-share or `:re:` keys for expired reactivation; never triggers if share was active pre-mutation. |
| **Rev-1** | **Access Request Already Granted:** Return `409 RECORDING_ACCESS_ALREADY_GRANTED` when caller already has access via an active share OR as the recording owner; zero side effects (no request row, no owner notification, no share mutation). | Enforced at the start of `requestAccess()` using `checkRecordingAccess`. |
| **Rev-2** | **PATCH Expiry Tri-State Semantics:** Omitted `expiresAt` leaves `expires_at` unchanged; explicit `expiresAt: null` removes expiry (`SET expires_at = NULL`); non-null ISO datetime sets/updates `expires_at`. | Distinct `undefined` vs `null` vs `Date` across Zod schema, service, and repository contract. |
| **Rev-3** | **Bulk Share Atomicity & HTTP Status:** Execute `POST /shares` in one atomic TX; deduplicate normalized emails within the request; return `201 Created` iff every processed item was newly created, else `200 OK` if ≥ 1 item already existed and was updated/reactivated. | Post-commit notifications never roll back committed bulk changes. |
| **Rev-4** | **Explicit Cross-Tenant Repository Allowlist:** Enumerate every individual cross-tenant repository method (6 methods strictly); all 14 owner-management methods bind `meetings.tenant_id = ${tenantId}`. | Documented in §6.2 & §9.3 with exact callers and scoping predicates. |
| **Rev-5** | **Owner Authorization Wording:** Use *"The recording owner is always authorized without requiring a share, subject to account, tenant, and recording availability checks"* consistently everywhere. | Owner never bypasses account, tenant, or recording availability checks. |
| **Rev-6** | **BigInt IDs at API & Cursor Boundaries:** Represent `recording_views.id` (and any recording BigInt ID) strictly as numeric strings in params, DTOs, and cursors; convert to `BigInt` inside the repository layer only; never expose raw `bigint` or use unsafe `Number()`. | Validated against 64-bit positive integer string pattern (`/^[1-9]\d{0,18}$/`). |
| **Rev-7** | **Scope Exclusions:** Desktop Screen `7.3` and the **Shared With Me** list/view are explicitly out of scope. | Recorded in §1.3 and `HANDOFF.md`. |
| **Rev-8** | **Access Request Approval — Expired & Revoked Share Reactivation:** Classify locked existing `email` share **before** mutating (`none \| active \| expired \| revoked`, using one transaction `now` timestamp; `revoked` takes precedence over `expired`) and capture `prevRevokedAt` & `prevExpiresAt` before any mutation. When `expired` (`revoked_at IS NULL && expires_at IS NOT NULL && expires_at <= now`) or `revoked` (`revoked_at IS NOT NULL`), reactivate in place preserving `id`, set `revoked_at = NULL`, `expires_at = NULL`, and `permission = 'view'` (per `Schema_Guides/Schema_meetings` & Requirement 10 — never auto-retaining prior `view_download`). Retain `view_download` and existing `expires_at` ONLY when genuinely `active` immediately before approval. | Enforced inside `approveAccessRequest` under `R1 → R2 → R3` locks before calling `upsertShareInTx`. Post-commit Email 12.3 dispatches using the corresponding `RQ-6-A` / `RQ-7-A` dedupe key (`new` / `:re:` / `:exp:`). |
| **Rev-9** | **Download Authorization — Exact `share_id` Selection Across Multiple Active Shares:** Evaluate all matching active shares for the user; a `view`-only share must never be treated as the source of download authorization. When another matching active share grants `view_download`, authorize download through that share and log `recording_views.share_id` to that `view_download` share's ID (deterministic tie-break `'email' > 'all_attendees' > 'all_company'`, `id ASC`). | `checkRecordingAccess` returns distinct `viewShareId` and `downloadShareId`; `downloadRecording` inserts `share_id = access.downloadShareId` (`null` for owner). |

### 3.2 Mandatory 12-Point Plan Review — Resolution Matrix

| # | Review Point | Proposal / Update | Actual Sources Reviewed | Resolution Status | Affected Areas | Required Tests | User Approval Needed? |
|---|---|---|---|---|---|---|---|
| **1** | Dynamic vs. snapshot (`all_attendees` / `all_company`) | Dynamic evaluation (`RQ-1-A`, `RQ-2-A`). | `meetings.prisma`, `participant.service.ts`, `waiting-room.service.ts`, `schema_lessons.txt` | **Confirmed (`RQ-1-A`, `RQ-2-A`):** `all_company` is dynamic; `all_attendees` evaluates non-kicked `meeting_participants`. | `recording-share.{repository,service}.ts` | New company hire gains access; disabled/deleted loses access; kicked excluded; waiting-room/invite-only denied. | **No** |
| **2** | Exact definition of active attendees | Unified non-kicked attendance + verified-email recipient filter (`Q2-A`, `RQ-2-A`). | `meetings.prisma`, `participant.{repository,service}.ts`, `identity.prisma`, `auth.repository.ts`, `invitation.repository.ts` | **Confirmed (`Q2-A`, `RQ-2-A`):** Never filter `left_at IS NULL`; `DISTINCT` / `EXISTS` for rejoining users; exclude `kicked_at IS NOT NULL` from both access & Email 12.3; exclude host & unverified/null-email from Email 12.3. | `recording-share.{repository,service}.ts` | Ended meeting (`left_at` set) allowed & emailed; rejoining user gets 1 email; host excluded; kicked excluded from both; guest (`user_id = NULL`) excluded. | **No** |
| **3** | Actual meaning of `notified_at`, Email 12.3 triggers & recipient retry behavior | Aggregate "≥ 1 queued" indicator; send on new create, revoked reactivation, and expired reactivation (3 distinct dedupe keys); best-effort per-recipient delivery (`attempts: 5` = 5 total processing attempts: 1 initial attempt + up to 4 retries) with no resend endpoint or recovery mechanism. | `notification.{service,jobs,tx-helpers}.ts`, `platform.prisma`, `queues.ts`, `constants.ts`, `worker.ts` | **Confirmed (`RQ-3-A`, amended `RQ-6-A`, `RQ-7-A`):** Aggregate `notified_at` semantics, Email 12.3 notification matrix (new / revoked reactivation / expired reactivation), three deterministic dedupe keys (new, `:re:`, `:exp:` from pre-mutation timestamps), and best-effort delivery via existing BullMQ `attempts: 5` (1 initial + up to 4 retries) confirmed; terminal `failed` / enqueue failures are not auto-retried and never alter committed shares or approvals; BullMQ replay is not a recovery mechanism unless row status returns to `queued`. | `recording-share.{service,repository}.ts`, `platform.seed.ts`, docs | Create, revoked-reactivation, and expired-reactivation send Email 12.3 with exact distinct dedupe keys (using pre-mutation `prevRevokedAt`/`prevExpiresAt`, revoked taking precedence over expired); already-active edits & repeated `POST`/`PATCH` send 0 emails; `{ queued: false }` leaves `notified_at = NULL` without rolling back share/approval; partial `all_attendees` enqueue sets `notified_at` when ≥ 1 queued. | **No** |
| **4** | What `recording_views` records | Authorized playback/download URL-issuance events. | `brd_extracted.txt` (`FR-REC-18`), `schema_lessons.txt`, Desktop Screen `5.4` | **Resolved:** Matches BRD, Schema Lessons (6 cols), and Screen `5.4`; documented as URL-issuance events, not watch time. | `recording-share.{service,routes}.ts`, docs | 1 `view` row per `/play`, 1 `download` row per `/download`; Screen `5.4` counts/lastViewedAt accurate. | **No** |
| **5** | Ordering between view logging & signed URL | Auth → file check → sign URL → insert view → return `200`. | `local.storage.ts`, `s3.storage.ts`, `drive.service.ts` | **Resolved:** Signing failure inserts 0 view rows; DB insert failure never returns URL; non-2PC boundary documented. | `recording-share.service.ts`, `storage/drive/recordings.service.ts` | Signing throws → 0 view rows; insert throws → no URL returned; unauthorized → neither called. | **No** |
| **6** | `PLATFORM_GLOBAL_MODELS` & explicit cross-tenant allowlist | Strict 14 owner-scoped vs. 6 explicitly allowlisted cross-tenant repository methods. | `tenant-scope.ts`, `eslint.config.js`, `recording.repository.ts` | **Resolved (`Rev-4`):** Every cross-tenant method individually named with scoping conditions & allowed callers (§6.2, §9.3). All owner methods bind `meetings.tenant_id = ${tenantId}`. | `tenant-scope.ts`, `recording-share.{repository,service}.ts` | Cross-tenant owner ops → `404`; cross-recording IDOR → `404`; same-tenant non-host → `403`; viewer on management routes fails closed. | **No** |
| **7** | User deletion & FK behavior | `RESTRICT` on `shared_by` / `views.user_id` / `requests.user_id`; `SET NULL` on `viewer_user_id`. | `user.service.ts`, `identity.public.ts`, `mail.deletion.jobs.ts`, `tenant-status.service.ts`, `billing.jobs.ts`, all `prisma/schema/*.prisma`, BRD `FR-VWR-08` & `§28` | **Confirmed (`RQ-4-A`):** Preserves audit/view history & Schema Lessons `NOT NULL` columns; `FR-VWR-08` soft-delete/anonymization implications documented. | `meetings.prisma`, `migration.sql`, `prisma/README.md`, `recording-share.service.ts` | Soft-deleted/disabled user denied immediately; historical views/shares/requests render cleanly. | **No** |
| **8** | Access-request approval & existing email share | Single TX (`R1→R2→R3`) approve + pre-mutation classification (`none \| active \| expired \| revoked`, capturing `prevRevokedAt` & `prevExpiresAt`) + insert/reactivate email share preserving `id`. | `schema_lessons.txt`, `Schema_Guides`, `Q6-A`, `Rev-8`, `RQ-7-A` | **Confirmed (`Q6-A`, `Rev-8`, `RQ-6-A`, `RQ-7-A`):** `revoked` takes precedence over `expired`; both clear `revoked_at = NULL` & `expires_at = NULL` and set `permission = 'view'` (never retaining prior `view_download`); only genuinely `active` shares retain `view_download` & `expires_at`; post-commit Email 12.3 uses new / `:re:` / `:exp:` dedupe key accordingly; rollback on failure. | `recording-share.{repository,service}.ts` | Approve new share (new key); approve reactivating **expired** share (`expires_at = NULL`, `revoked_at = NULL`, `permission = 'view'`, `:exp:` key from pre-mutation `prevExpiresAt`, preserving `id`); approve reactivating **revoked** share even with past `expires_at` (`revoked` precedence, `:re:` key); expired/revoked `view_download` does NOT retain `view_download`; genuinely active `view_download` retains permission & sends 0 Email 12.3; rollback on upsert failure. | **No** |
| **9** | Consistent lock ordering | Strict `R1 recordings → R2 recording_access_requests → R3 recording_shares` (sorted by `(audience, email ?? '')`). | `AGENTS.md`, `recording.repository.ts`, all write paths | **Resolved:** Audited across all write paths & nested helpers; `upsertShareInTx` never acquires `R1`/`R2`. | `recording-share.{repository,service}.ts` | Exact lock-order assertions (`R1→R2→R3`, sorted emails); `P2002`/`1062` mapping; concurrent approve/deny conflict. | **No** |
| **10** | Immediate revocation vs. signed-URL TTL | Accept 300s TTL residual window; document explicitly. | `local.storage.ts`, `s3.storage.ts`, `drive.service.ts` | **Confirmed (`RQ-5-A`):** Revocation immediately blocks subsequent `/play` & `/download`, cannot invalidate already-issued 300s URLs before expiry. | `recording-share.service.ts`, docs | Revoke blocks next `/play` & `/download` (`403`); signed URL requested with `300s` TTL. | **No** |
| **11** | Email 12.3 links & viewer auth | Frontend link `${FRONTEND_URL}/recordings/:id` only; verified-email login link. | `auth.{routes,service,deps}.ts`, `wire-identity-deps.ts`, Desktop Screens `7.1`, `7.4`, Email `12.3` | **Resolved:** Never embeds storage URL; unauthenticated `401` (zero metadata); verified email required for access & `linkViewerSharesByEmail`; mismatched email `403` (zero metadata). Screen `7.3` out of scope (`Rev-7`). | `recording-share.service.ts`, `auth.{deps,service}.ts`, `wire-identity-deps.ts` | Email 12.3 link format; unauthenticated `401`; mismatched/unverified email `403`; verified login links `viewer_user_id`. | **No** |
| **12** | Concurrency tests vs. real MySQL verification | Strict split between Stage 2 offline Jest & separately approved Pre-PR Gate. | `AGENT/TASK_INSTRUCTIONS.md` (§8, §9), `prisma/README.md`, `test-db.ts` | **Resolved:** Offline Jest proves logic/error-mapping/rollback/lock-order only; real MySQL 8.0.16+ InnoDB & Redis/BullMQ verification deferred to Pre-PR Verification Gate. | `recording-share.{service,routes}.test.ts`, `IMPLEMENTATION_REPORT.md`, `HANDOFF.md` | Offline Jest suite in Stage 2; Pre-PR Gate checklist itemized in §12.2. | **No** |

### 3.3 Remaining Unresolved Questions

**None.** All six initial questions (`Q1`–`Q6`), all seven review questions (`RQ-1`–`RQ-7`, including **RQ-7 Resolved — Option A approved by the user**), all nine Stage 1 revision rules (`Rev-1`–`Rev-9`), and all 12 mandatory review points are resolved and confirmed.

*Approval gate note:* Resolving `RQ-7` completes all open design decisions, but **explicit user approval of this complete revised Stage 1 plan is still required** (alongside the upstream merge of `feat/meetings-cloud-recordings` into `main`) before creating `feat/meetings-recording-shares` or starting Stage 2.

*Conflict check:* Zero contradictions exist across `Q1-A`–`Q6-A`, `RQ-1-A`–`RQ-7-A` (with `RQ-6-A` explicitly amended by `RQ-7-A` to include expired-share reactivation), `Rev-1`–`Rev-9`, and the 12 review points.

---

## 4. Existing Functionality & Components to Reuse

- **`src/core/auth/require-auth.ts` (`requireAuth`):** Enforces active non-revoked `full` session (`401 UNAUTHORIZED` / `SESSION_EXPIRED` when missing/invalid, rejects `pre_domain` sessions with `403`, rejects `disabled`/`deleted` users with `401`, defaults `tenantStatus = "active"` for `viewer` accounts with `tenantId = undefined`).
- **`src/core/auth/require-status.ts` (`requireStatus`):** Enforces BRD §25 (`"full"` for share mutations & access-request decisions; `"read-only"` for list/views/play/download/request-access).
- **`src/core/http/validate.ts` (`validate`) & `src/core/http/rate-limit.ts` (`rateLimitByUser`):** Strict Zod validation middleware and Redis per-user rate limiting (dedicated prefix `rec-access-req` on `POST /access-requests`).
- **`src/core/utils/email.ts` (`normalizeEmail`):** Canonical email trimming, lowercasing, and RFC format validation.
- **`src/core/db/transaction.ts` (`withTransaction`) & `src/core/db/client.ts` (`db`):** Transaction wrapper and Prisma client.
- **`src/core/errors/app-error.ts`, `error-codes.ts`, `messages.{ar,en}.ts`:** Unified `{ code, message, details }` bilingual error catalog.
- **`src/modules/storage/index.ts` & `src/modules/storage/drive/recordings.service.ts`:** Additive read-only exports `getRecordingFileDescriptor(tenantId, fileId)` (checks `deleted_at IS NULL`) and `getRecordingSignedUrl(objectKey, fileName, mimeType, disposition, expiresInSeconds = 300)` wrapping `objectStorage.getDownloadUrl`.
- **`src/modules/identity/index.ts` (`recordAudit`, `identity.public.ts`):** Reuse `recordAudit`; add narrow read-only helpers (`findUserAccessProfileById`, `findUserSummariesByIdsGlobal`, `findTenantBasicInfoById`, `findActiveVerifiedUsersByIds`).
- **`src/modules/identity/auth/auth.deps.ts` & `src/apps/wire-identity-deps.ts`:** Composition-root DI connecting post-login verified-email backfill to `meetings.linkViewerSharesByEmail` with **0** circular dependencies.
- **`src/modules/platform/index.ts` (`notify`):** Enqueues Email 12.3 (`recording.shared`) and owner access-request notifications (`recording.access_requested`) onto BullMQ `notifications` with `dedupeKey` protection.

---

## 5. Files & Modules to Create or Modify (Stage 2 Only — After Explicit Approval)

### 5.1 Files to Populate / Create (`src/modules/meetings/recording-shares/`)
- `recording-share.schemas.ts` — `.strict()` Zod schemas for params (`id`, `shareId`, `requestId`), `createRecordingShareSchema` (strict `audience ∈ {email, all_attendees, all_company}`, `emails[]` 1..50 normalized & deduplicated iff `audience = 'email'`, `permission` default `'view'`, optional future `expiresAt`), `updateRecordingShareSchema` (tri-state `expiresAt`: omitted = unchanged, `null` = remove expiry, future ISO datetime = set/update; requires at least one of `permission` or `expiresAt` key present), `listRecordingViewsQuerySchema`, `listAccessRequestsQuerySchema`, and base64url cursor codecs (`views`: `{ c: ISOString, i: PositiveBigIntString }`; `accessRequests`: `{ c: ISOString, i: UUID }`).
- `recording-share.repository.ts` — Parameterized `Prisma.sql` repository implementing the exact 14 tenant-scoped owner methods and 6 explicitly allowlisted cross-tenant methods defined in §6.2 / §9.3; converts validated string view IDs to native `BigInt` strictly inside the repository and returns string-convertible `bigint` internally (serialized to `string` in service DTOs).
- `recording-share.service.ts` — `RecordingShareService` (injectable `deps`) implementing `checkRecordingAccess`, `linkViewerSharesByEmail`, `createShares`, `listShares`, `updateShare`, `revokeShare`, `playRecording`, `downloadRecording`, `listViews`, `requestAccess`, `listAccessRequests`, `approveAccessRequest`, `denyAccessRequest`, plus post-commit Email 12.3 & `recording.access_requested` dispatch.
- `recording-share.controller.ts` — Thin Express controllers delegating to `recordingShareService` (sets `201` vs `200` on `POST /shares` strictly from `service.createShares` result flag `allCreated`).
- `recording-share.routes.ts` — Express router mounted under `/api/v1/recordings` behind `requireAuth`.
- `recording-share.service.test.ts` — Comprehensive Jest unit, authorization, rollback, ordering, BigInt-string, tri-state PATCH, bulk atomicity, and simulated concurrency tests.
- `recording-share.routes.test.ts` — Supertest HTTP route, middleware, status (`201` vs `200` bulk rule), validation (`.strict()`, no public link, BigInt cursor string validation), and bilingual error tests.

### 5.2 Existing Files to Modify (Stage 2 Only — After Explicit Approval)
- `prisma/schema/meetings.prisma` & `prisma/schema/identity.prisma` — Add 4 enums + 3 models (`RecordingShare`, `RecordingView`, `RecordingAccessRequest`) + relations on `Recording` and `User`.
- `prisma/migrations/20261215120000_meetings_recording_shares/migration.sql` — Hand-written additive migration (**PREPARED ONLY — NOT APPLIED**).
- `prisma/README.md` — Add §34 documenting all constraints, `VIRTUAL pending_key`, indexes, MySQL Error 3823 rationale, and `RQ-4-A` FK policy + `FR-VWR-08` implications.
- `prisma/seed/platform.seed.ts` — Add bilingual (`ar`/`en`) `recording.shared` (Email 12.3) and `recording.access_requested` (`email` + `in_app`, `Q4-A`) notification templates.
- `src/core/db/tenant-scope.ts` — Register `"RecordingShare"`, `"RecordingView"`, `"RecordingAccessRequest"` in `PLATFORM_GLOBAL_MODELS` with explicit scoping caveat comment (Point 6).
- `src/core/errors/{error-codes,messages.ar,messages.en}.ts` — Register localized error codes: `RECORDING_ACCESS_DENIED` (403), `RECORDING_DOWNLOAD_NOT_ALLOWED` (403), `RECORDING_UNAVAILABLE` (403), `RECORDING_NOT_READY` (409), `RECORDING_FILE_UNAVAILABLE` (404), `RECORDING_SHARE_NOT_FOUND` (404), `RECORDING_SHARE_REVOKED` (409), `RECORDING_ACCESS_ALREADY_GRANTED` (409), `RECORDING_ACCESS_REQUEST_ALREADY_PENDING` (409), `RECORDING_ACCESS_REQUEST_NOT_FOUND` (404), `RECORDING_ACCESS_REQUEST_NOT_PENDING` (409).
- `src/modules/meetings/{meetings.router,index}.ts` — Mount `recordingShareRoutes` under `/recordings` behind `requireAuth`; export `checkRecordingAccess`, `linkViewerSharesByEmail`, `recordingShareService`, `RecordingShareService`, and DTO/access types.
- `src/modules/storage/{drive/recordings.service,index}.ts` — Export `getRecordingFileDescriptor` and `getRecordingSignedUrl` (read-only; zero mutations to viewer Drive/pools).
- `src/modules/identity/{identity.public,index,auth/auth.deps,auth/auth.service}.ts` & `src/apps/wire-identity-deps.ts` — Read-only user/tenant lookup helpers + optional verified-email sign-in callback wired at composition root (`0` cycles).
- `tests/setup/test-db.ts` — Add `recording_access_requests`, `recording_views`, `recording_shares` before `recordings` in `cleanDatabase()`.

---

## 6. Integrations, Dependencies, and Repository Method Contracts

### 6.1 Module Dependencies (`npm run check:circular` = `0` cycles)
- `meetings/recording-shares` → `storage/index.ts`, `identity/index.ts`, `platform/index.ts`, `core/*`.
- `identity/auth` NEVER imports `meetings`; `src/apps/wire-identity-deps.ts` wires `configureAuthRecordingShareDeps({ linkViewerSharesByEmail })` at startup (optional no-op if unwired in isolated unit tests).
- Future Viewer Accounts module imports `checkRecordingAccess` and `linkViewerSharesByEmail` from `src/modules/meetings/index.ts`.
- Upstream `feat/meetings-cloud-recordings` rows (`recordings`, `drive_files`) are read/reused without altering upstream behavior. No new npm dependencies.

### 6.2 Repository Method Contracts (`recording-share.repository.ts`)

#### A. Tenant-Scoped Owner-Management Methods (ALL Bind `meetings.tenant_id = ${tenantId}`)
1. `lockRecordingForOwner(tx, tenantId, recordingId)` — `SELECT ... FROM recordings r JOIN meetings m ON m.id = r.meeting_id WHERE r.id = ${recordingId} AND m.tenant_id = ${tenantId} FOR UPDATE`.
2. `findRecordingForOwner(client, tenantId, recordingId)` — read-only variant of #1.
3. `listSharesForOwner(client, tenantId, recordingId)` — lists `recording_shares` + aggregated `recording_views` stats (`viewCount`, `downloadCount`, `lastViewedAt`) joined through `recordings r JOIN meetings m ... WHERE r.id = ${recordingId} AND m.tenant_id = ${tenantId}`.
4. `lockShareByIdForOwner(tx, tenantId, recordingId, shareId)` — locks `recording_shares` joined through `recordings` & `meetings` (`WHERE rs.id = ${shareId} AND rs.recording_id = ${recordingId} AND m.tenant_id = ${tenantId} FOR UPDATE`).
5. `lockShareByTargetForOwner(tx, tenantId, recordingId, audience, email)` — locks matching share target joined through `recordings` & `meetings` (`WHERE rs.recording_id = ${recordingId} AND m.tenant_id = ${tenantId} AND rs.audience = ${audience} AND (email match or IS NULL) FOR UPDATE`).
6. `upsertShareInTx(tx, input)` — inserts a new share or updates/reactivates a locked existing share row preserving `id` using caller-resolved `{ permission, expiresAt, revokedAt, viewerUserId, sharedBy }`; caller MUST already hold `R1` (`lockRecordingForOwner`) and `R3` (`lockShareByTargetForOwner`) and MUST classify the locked row's prior state (`none | active | expired | revoked`) **before** calling `upsertShareInTx` (`Rev-8`); never acquires `R1` or `R2`.
7. `updateShareInTx(tx, recordingId, shareId, patch: { permission?: RecordingSharePermission; expiresAt?: Date | null | undefined })` — updates `permission` when defined, and applies tri-state `expiresAt` (`undefined` = omit column from `SET`, `null` = `SET expires_at = NULL`, `Date` = `SET expires_at = ${date}`) scoped by `WHERE id = ${shareId} AND recording_id = ${recordingId}`.
8. `revokeShareInTx(tx, recordingId, shareId, now)` — `UPDATE recording_shares SET revoked_at = COALESCE(revoked_at, ${now}) WHERE id = ${shareId} AND recording_id = ${recordingId}`.
9. `listViewsForOwner(client, tenantId, recordingId, params: { action?, cursor?: { createdAt: Date; id: string }, limit })` — joins `recording_views rv JOIN recordings r JOIN meetings m WHERE rv.recording_id = ${recordingId} AND m.tenant_id = ${tenantId}`; converts validated string `cursor.id` to `BigInt(cursor.id)` inside the SQL predicate (`rv.created_at < ... OR (rv.created_at = ... AND rv.id < ${BigInt(cursor.id)})`); orders `rv.created_at DESC, rv.id DESC`.
10. `listAccessRequestsForOwner(client, tenantId, recordingId, params: { status?, cursor?: { createdAt: Date; id: string }, limit })` — joins `recording_access_requests rar JOIN recordings r JOIN meetings m WHERE rar.recording_id = ${recordingId} AND m.tenant_id = ${tenantId}`.
11. `lockAccessRequestForOwner(tx, tenantId, recordingId, requestId)` — locks `recording_access_requests` joined through `recordings` & `meetings` (`WHERE rar.id = ${requestId} AND rar.recording_id = ${recordingId} AND m.tenant_id = ${tenantId} FOR UPDATE`).
12. `transitionAccessRequestInTx(tx, recordingId, requestId, toStatus: "approved" | "denied")` — conditional `UPDATE recording_access_requests SET status = ${toStatus} WHERE id = ${requestId} AND recording_id = ${recordingId} AND status = 'pending'`.
13. `findEligibleAttendeeUserIdsForOwner(client, tenantId, meetingId, hostUserId)` — selects `DISTINCT mp.user_id` joined through `meetings m` where `m.id = ${meetingId} AND m.tenant_id = ${tenantId} AND mp.user_id IS NOT NULL AND mp.user_id <> ${hostUserId}` AND `NOT EXISTS (SELECT 1 FROM meeting_participants mp2 WHERE mp2.meeting_id = mp.meeting_id AND mp2.user_id = mp.user_id AND mp2.kicked_at IS NOT NULL)`.
14. `markShareNotifiedForOwner(client, tenantId, recordingId, shareId, notifiedAt)` — tenant-scoped `UPDATE recording_shares rs JOIN recordings r ON r.id = rs.recording_id JOIN meetings m ON m.id = r.meeting_id SET rs.notified_at = ${notifiedAt} WHERE rs.id = ${shareId} AND rs.recording_id = ${recordingId} AND m.tenant_id = ${tenantId}`.

#### B. Explicit Cross-Tenant Repository Allowlist (ONLY These 6 Methods — Zero Others Permitted)
See full allowlist table with justification, scoping conditions, and permitted callers in **§9.3**.

---

## 7. Database and Prisma Schema Changes (Prepared Only in Stage 2)

### 7.1 Tables & Exact Schema Mapping (`prisma/schema/meetings.prisma`)
1. **`recording_shares` (`RecordingShare`, exact 10 Schema Lessons columns — no new tracking tables):**
   - `id CHAR(36) PK`, `recording_id CHAR(36) NOT NULL`, `audience ENUM('email','all_attendees','all_company') NOT NULL`, `email VARCHAR(255) NULL`, `viewer_user_id CHAR(36) NULL`, `permission ENUM('view','view_download') NOT NULL DEFAULT 'view'`, `expires_at DATETIME(3) NULL`, `revoked_at DATETIME(3) NULL`, `shared_by CHAR(36) NOT NULL`, `notified_at DATETIME(3) NULL`.
   - `CONSTRAINT recording_shares_email_required_chk CHECK ((audience = 'email' AND email IS NOT NULL) OR (audience <> 'email' AND email IS NULL))`
   - `UNIQUE INDEX recording_shares_recording_audience_email_uq (recording_id, audience, email)`
   - Indexes: `(email)`, `(viewer_user_id)`, `(shared_by)`.
   - FKs (`RQ-4-A`): `recording_id -> recordings(id) ON DELETE CASCADE ON UPDATE RESTRICT`; `viewer_user_id -> users(id) ON DELETE SET NULL ON UPDATE RESTRICT`; `shared_by -> users(id) ON DELETE RESTRICT ON UPDATE RESTRICT`.
2. **`recording_views` (`RecordingView`, exact 6 Schema Lessons columns):**
   - `id BIGINT NOT NULL AUTO_INCREMENT PK`, `recording_id CHAR(36) NOT NULL`, `share_id CHAR(36) NULL`, `user_id CHAR(36) NOT NULL`, `action ENUM('view','download') NOT NULL`, `created_at DATETIME(3) NOT NULL DEFAULT CURRENT_TIMESTAMP(3)`.
   - Indexes: `(recording_id, created_at)` (InnoDB physically appends PK `id` for zero-filesort cursor paging), `(user_id, created_at)`, `(share_id)`.
   - FKs (`RQ-4-A`): `recording_id -> recordings(id) ON DELETE CASCADE ON UPDATE RESTRICT`; `share_id -> recording_shares(id) ON DELETE SET NULL ON UPDATE RESTRICT`; `user_id -> users(id) ON DELETE RESTRICT ON UPDATE RESTRICT`.
3. **`recording_access_requests` (`RecordingAccessRequest`, exact 5 Schema Lessons columns + 1 VIRTUAL generated column):**
   - `id CHAR(36) PK`, `recording_id CHAR(36) NOT NULL`, `user_id CHAR(36) NOT NULL`, `status ENUM('pending','approved','denied') NOT NULL DEFAULT 'pending'`, `created_at DATETIME(3) NOT NULL DEFAULT CURRENT_TIMESTAMP(3)`.
   - `pending_key VARCHAR(72) GENERATED ALWAYS AS (IF(status = 'pending', CONCAT(recording_id, user_id), NULL)) VIRTUAL` + `UNIQUE INDEX recording_access_requests_one_pending_uq (pending_key)`.
   - **`VIRTUAL` (not `STORED`):** Required by MySQL 8.0.16+ (Error 3823) so `recording_id` can use `ON DELETE CASCADE ON UPDATE RESTRICT`. Mapped in Prisma as read-only `String?`; NEVER written by application code.
   - Indexes: `(recording_id, status, created_at)`, `(user_id)`.
   - FKs (`RQ-4-A`): `recording_id -> recordings(id) ON DELETE CASCADE ON UPDATE RESTRICT`; `user_id -> users(id) ON DELETE RESTRICT ON UPDATE RESTRICT`.

### 7.2 Migration & Future `FR-VWR-08` Policy Notes
- `prisma/migrations/20261215120000_meetings_recording_shares/migration.sql` is **prepared only** in Stage 2 (`npx prisma validate` only). `prisma migrate deploy`, `prisma generate`, and `npm run db:seed` remain forbidden until a separately approved Pre-PR Verification Gate.
- **Future `FR-VWR-08` implication (`RQ-4-A`):** Because `recording_views.user_id`, `recording_access_requests.user_id`, and `recording_shares.shared_by` use `ON DELETE RESTRICT`, future 12-month unused viewer cleanup (`FR-VWR-08`) and tenant deletion jobs must soft-delete/anonymize `users` rows or explicitly archive/delete dependent child rows in a transaction before any hard `DELETE FROM users`.

---

## 8. API Endpoints, Validation, and Request/Response Examples

All endpoints mount under `/api/v1/recordings` behind `requireAuth` (no unauthenticated endpoint, no public-link endpoint).

### 8.1 Endpoint Summary

| Method | Full Mounted Path | Guards | Actor Scope | HTTP Status & Semantics |
|---|---|---|---|---|
| `POST` | `/api/v1/recordings/:id/shares` | `requireAuth`, `requireStatus("full")`, `validate` | Owner (`meetings.host_user_id`) | **`201 Created`** iff every requested item was newly created; **`200 OK`** if ≥ 1 item already existed and was updated/reactivated (`Rev-3`). Single atomic TX (`R1→R3`) captures pre-mutation state (`none \| active \| expired \| revoked`), `prevRevokedAt`, and `prevExpiresAt`; queues Email 12.3 post-commit **only** for newly created, revoked-reactivated, or expired-reactivated eligible items (`Q2-A`, `RQ-3-A`, `RQ-6-A`, `RQ-7-A`). |
| `GET` | `/api/v1/recordings/:id/shares` | `requireAuth`, `requireStatus("read-only")`, `validate` | Owner | `200 OK` `{ items: [...] }` with `viewCount`, `downloadCount`, `lastViewedAt` (Screen `5.4`). |
| `PATCH` | `/api/v1/recordings/:id/shares/:shareId` | `requireAuth`, `requireStatus("full")`, `validate` | Owner | `200 OK` updated share. Tri-state `expiresAt`: omitted = unchanged, `null` = remove expiry, future ISO datetime = set/update (`Rev-2`). Rejects revoked share with `409 RECORDING_SHARE_REVOKED`. Never sends Email 12.3. |
| `DELETE` | `/api/v1/recordings/:id/shares/:shareId` | `requireAuth`, `requireStatus("full")`, `validate` | Owner | `200 OK` idempotent revoke (`revoked_at = COALESCE(revoked_at, NOW(3))`), blocking all subsequent `/play` & `/download` requests (already-issued 300s URLs expire naturally per `RQ-5-A`). |
| `GET` | `/api/v1/recordings/:id/play` | `requireAuth`, `requireStatus("read-only")`, `validate` | Authorized owner (without requiring a share, subject to account/tenant/recording availability checks) OR active matching share | `200 OK` `{ url, expiresIn: 300, canDownload, recording: { id, meetingTitle, startedAt, durationSeconds, ownerName } }` (`Q3-A`); `inline` MP4 URL + 1 `recording_views (action='view', share_id = access.viewShareId)` URL-issuance row (`Rev-9`). |
| `GET` | `/api/v1/recordings/:id/download` | `requireAuth`, `requireStatus("read-only")`, `validate` | Authorized owner OR active matching `view_download` share | `200 OK` `{ url, expiresIn: 300, fileName }`; `attachment` MP4 URL + 1 `recording_views (action='download', share_id = access.downloadShareId)` URL-issuance row (`share_id` strictly identifies the `view_download` share that authorized download, never a `view`-only share; `Rev-9`). No matching `view_download` share → `403 RECORDING_DOWNLOAD_NOT_ALLOWED`. |
| `GET` | `/api/v1/recordings/:id/views` | `requireAuth`, `requireStatus("read-only")`, `validate` | Owner | `200 OK` `{ items: [{ id: "<bigint-string>", ... }], nextCursor }`; query `?action=view\|download&limit=20&cursor=...`. |
| `POST` | `/api/v1/recordings/:id/access-requests` | `requireAuth`, `requireStatus("read-only")`, `rateLimitByUser`, `validate` | Signed-in verified user without access | `201 Created` `{ id, recordingId, status: "pending", createdAt }`. Already has access (active share OR recording owner) → `409 RECORDING_ACCESS_ALREADY_GRANTED` (zero side effects). Duplicate pending → `409 RECORDING_ACCESS_REQUEST_ALREADY_PENDING`. Post-commit `in_app` + `email` to owner (`Q4-A`). |
| `GET` | `/api/v1/recordings/:id/access-requests` | `requireAuth`, `requireStatus("read-only")`, `validate` | Owner | `200 OK` `{ items: [...], nextCursor }`; query `?status=pending\|approved\|denied&limit=20&cursor=...`. |
| `POST` | `/api/v1/recordings/:id/access-requests/:requestId/approve` | `requireAuth`, `requireStatus("full")`, `validate` | Owner | `200 OK` `{ request, share }`; single TX (`R1→R2→R3`) sets `approved`, captures `now` + pre-mutation `prevRevokedAt`/`prevExpiresAt`, classifies any existing `email` share **before** mutation (`none \| active \| expired \| revoked`, `revoked` takes precedence), and inserts/reactivates email share preserving `id` (`revoked`/`expired` → `revoked_at = NULL`, `expires_at = NULL`, `permission = 'view'`; only genuinely `active` retains `view_download` & `expires_at`, `Q6-A`, `Rev-8`); queues Email 12.3 post-commit according to the new / revoked / expired transition (`RQ-6-A`, `RQ-7-A`). |
| `POST` | `/api/v1/recordings/:id/access-requests/:requestId/deny` | `requireAuth`, `requireStatus("full")`, `validate` | Owner | `200 OK` `{ id, recordingId, userId, status: "denied", createdAt }`. |

### 8.2 Concrete Request/Response Examples & Validation Rules

- **`POST /api/v1/recordings/:id/shares`** (`.strict()`):
  - Request (email audience; duplicates like `["Alice@Example.com", "alice@example.com"]` normalized & deduplicated to `["alice@example.com"]`; `1..50` emails):
    ```json
    {
      "audience": "email",
      "emails": ["karim.m@gmail.com", "hala@cairo-schools.eg"],
      "permission": "view",
      "expiresAt": "2027-01-31T23:59:59.000Z"
    }
    ```
  - Request (`all_attendees` / `all_company` — `emails` MUST be omitted):
    ```json
    { "audience": "all_attendees", "permission": "view_download" }
    ```
  - Response (`201 Created` if all newly created; `200 OK` if ≥ 1 already existed and was updated/reactivated):
    ```json
    {
      "items": [
        {
          "id": "550e8400-e29b-41d4-a716-446655440000",
          "recordingId": "30000000-0000-4000-8000-000000000001",
          "audience": "email",
          "email": "karim.m@gmail.com",
          "viewerUserId": null,
          "permission": "view",
          "expiresAt": "2027-01-31T23:59:59.000Z",
          "revokedAt": null,
          "sharedBy": "aaaaaaaa-aaaa-4aaa-8aaa-aaaaaaaaaaaa",
          "notifiedAt": "2026-12-10T11:00:01.123Z"
        }
      ]
    }
    ```
- **`PATCH /api/v1/recordings/:id/shares/:shareId`** (`.strict()`, tri-state `expiresAt`):
  - Update permission only (`expiresAt` omitted → existing `expires_at` untouched):
    ```json
    { "permission": "view_download" }
    ```
  - Remove expiry explicitly (`expiresAt: null` → `SET expires_at = NULL`):
    ```json
    { "expiresAt": null }
    ```
  - Set/update expiry (`expiresAt` non-null future ISO datetime):
    ```json
    { "expiresAt": "2027-02-15T12:00:00.000Z" }
    ```
  - Empty body `{}` → `422 VALIDATION_FAILED`. Past `expiresAt` → `422 VALIDATION_FAILED`.
- **`GET /api/v1/recordings/:id/views`** (BigInt IDs & cursors strictly as strings):
  - Response (`200 OK`):
    ```json
    {
      "items": [
        {
          "id": "9007199254740993",
          "shareId": "550e8400-e29b-41d4-a716-446655440000",
          "userId": "dddddddd-dddd-4ddd-8ddd-dddddddddddd",
          "userFullName": "Karim Mansour",
          "userEmail": "karim.m@gmail.com",
          "action": "view",
          "createdAt": "2026-12-10T11:05:00.000Z"
        }
      ],
      "nextCursor": "eyJjIjoiMjAyNi0xMi0xMFQxMTowNTowMC4wMDBaIiwiaSI6IjkwMDcxOTkyNTQ3NDA5OTMifQ"
    }
    ```
  - Cursor payload (base64url JSON): `{ "c": "<ISO-8601 UTC>", "i": "<positive-64bit-int-string>" }` — validated against `/^[1-9]\d{0,18}$/` and `<= 9223372036854775807n`; never cast through `Number(...)`.
- **`GET /api/v1/recordings/:id/play`** (Authorized vs Denied):
  - Authorized (`200 OK`): `{ "url": "...", "expiresIn": 300, "canDownload": false, "recording": { "id": "...", "meetingTitle": "Client Demo", "startedAt": "...", "durationSeconds": 3012, "ownerName": "Sara Fouad" } }`
  - Unauthorized existing recording (`403 RECORDING_ACCESS_DENIED`, zero recording metadata): `{ "code": "RECORDING_ACCESS_DENIED", "message": "...", "details": { "canRequestAccess": true, "hasPendingRequest": false } }`
- **`POST /api/v1/recordings/:id/access-requests`**:
  - Already has access (active share OR owner): `409 RECORDING_ACCESS_ALREADY_GRANTED` (no row created, no owner notification, no share mutation).
  - Already pending: `409 RECORDING_ACCESS_REQUEST_ALREADY_PENDING`.

---

## 9. Authentication, Authorization, Security, and Tenant Isolation

### 9.1 Authorization Matrix & Owner Rule
- **No Public Links (`BR-24`, `FR-REC-14`, `FR-REC-15`):** All `/api/v1/recordings/*` routes sit behind `requireAuth`; `audience` excludes public links; Drive `share-link.service.ts` already blocks recording public links with `422 DRIVE_SHARE_LINK_RECORDING_FORBIDDEN`.
- **Owner Authorization Rule (`Rev-5`):** **The recording owner is always authorized without requiring a share, subject to account, tenant, and recording availability checks.** Being the owner never bypasses:
  - Caller account checks (`requireAuth`, `user.status === 'active'`, `user.deletedAt === null`),
  - Tenant status checks (`requireStatus("read-only" | "full")` and `Q5-A` owning-tenant check: `trial | active | past_due | restricted` allowed; `suspended | cancelled | deleted | blocked` denied with `403 RECORDING_UNAVAILABLE`),
  - Recording availability checks (recording exists `404 NOT_FOUND`, playable status `ready | stopped_no_space` else `409 RECORDING_NOT_READY`, non-trashed Drive file descriptor else `404 RECORDING_FILE_UNAVAILABLE`).
- **Dual Status Enforcement (`Q5-A`):** Both caller account status and recording-owning tenant status are enforced; neither bypasses the other.
- **Verified Email Enforcement (`FR-VWR-02`, `BR-25`, Point 11):** `audience = 'email'` shares match ONLY when `user.emailVerifiedAt !== null` and `normalizeEmail(user.email) === share.email`. `linkViewerSharesByEmail` runs ONLY when `user.emailVerifiedAt !== null`. `POST /access-requests` rejects unverified emails with `403 EMAIL_NOT_VERIFIED`.
- **Zero Pre-Authorization Metadata Leakage (`Q3-A`, Screen `7.4`):** Authorization runs BEFORE checking recording `status` or Drive file availability.
- **Multi-Share Evaluation & Action-Bound `share_id` Selection (`Rev-9`):**
  - `checkRecordingAccess(recordingId, userId)` loads **all** active shares for the recording (`findActiveSharesForRecording`) and evaluates every share against the user's verified email (`email`), non-kicked attendance (`all_attendees`), and dynamic company membership (`all_company`), collecting the full `matchingShares` array without short-circuiting on the first DB row.
  - Filter `downloadShares = matchingShares.filter((s) => s.permission === "view_download")`.
  - Select deterministically using audience precedence `'email' > 'all_attendees' > 'all_company'` (tie-broken by `id ASC` so selection never depends on MySQL row scan order):
    - `viewShareId`: first element of sorted `matchingShares` (`null` for owner).
    - `downloadShareId`: first element of sorted `downloadShares` (`null` when `downloadShares.length === 0` or for owner).
    - `canDownload`: `isOwner || downloadShares.length > 0`.
  - **Example:** User has active `email` share (`id = share_email`, `permission = 'view'`) AND active `all_company` share (`id = share_company`, `permission = 'view_download'`).
    - `matchingShares = [share_email, share_company]`; `downloadShares = [share_company]`.
    - `GET /play` records `recording_views(action = 'view', share_id = share_email)`.
    - `GET /download` authorizes via `share_company` and records `recording_views(action = 'download', share_id = share_company)` — never `share_email`.
  - If all matching active shares have `permission = 'view'`, `downloadShares` is empty → `canDownload = false`, `downloadShareId = null`, and `GET /download` returns `403 RECORDING_DOWNLOAD_NOT_ALLOWED` with `0` view rows inserted.
- **Pre-Mutation Share State Classification on Access-Request Approval & Share Reactivation (`Rev-8`, `RQ-7-A`):**
  - Inside the transaction (`R1 → R2 → R3` for `approveAccessRequest`; `R1 → R3` for `createShares`), capture one timestamp `now = new Date()` and capture `prevRevokedAt = existingShare?.revokedAt ?? null` and `prevExpiresAt = existingShare?.expiresAt ?? null` **strictly before** modifying `expires_at` or `revoked_at`:
    1. `none`: `existingShare === null` → insert new `email` share (`permission = 'view'`, `expires_at = NULL`, `revoked_at = NULL` in approval); post-commit notification trigger = `'new'`.
    2. `revoked` *(takes precedence over `expired`)*: `existingShare.revokedAt !== null` → reactivate in place preserving `id`; in approval, set `revoked_at = NULL`, `expires_at = NULL`, `permission = 'view'` (does **not** retain old `view_download`); post-commit notification trigger = `'revoked_reactivation'` using captured `prevRevokedAt`.
    3. `expired`: `existingShare.revokedAt === null && existingShare.expiresAt !== null && existingShare.expiresAt <= now` → reactivate in place preserving `id`; in approval, set `revoked_at = NULL`, `expires_at = NULL` (so the approved user does not keep receiving `403` from the old expiration timestamp), `permission = 'view'` (per `Schema_Guides/Schema_meetings` & Requirement 10 — does **not** retain old `view_download`); post-commit notification trigger = `'expired_reactivation'` using captured `prevExpiresAt`.
    4. `active`: `existingShare.revokedAt === null && (existingShare.expiresAt === null || existingShare.expiresAt > now)` → in approval, preserve `id`, retain `existingShare.permission` (including `view_download`) and `existingShare.expiresAt`, and backfill `viewer_user_id` if `NULL`; post-commit notification trigger = `'none'` (never sends Email 12.3).
  - Edge case (`revoked` AND expired, i.e., `revoked_at IS NOT NULL && expires_at <= now`): **always classified as `revoked` (never `expired`)**, clearing both `revoked_at = NULL` and `expires_at = NULL`, setting `permission = 'view'` on approval, and using the `:re:${prevRevokedAt.toISOString()}:` dedupe key.

### 9.2 Owner-Management Tenant Isolation
- All 14 owner-management repository methods (§6.2 A) explicitly join `recordings r JOIN meetings m ON m.id = r.meeting_id` and bind `m.tenant_id = ${actor.tenantId}`:
  - Cross-tenant `recordingId` → `404 NOT_FOUND`.
  - Same-tenant `recordingId` where `m.host_user_id !== actor.userId` → `403 FORBIDDEN`.
  - Viewer (`actor.tenantId === undefined`) on any owner-management route → fails closed (`403` / `404`).
  - Child `shareId` / `requestId` mutations ALWAYS bind both `id` AND `recording_id = ${recordingId}` (cross-recording IDOR → `404`).
- Existing `GET /api/v1/recordings` and `GET /api/v1/recordings/:id` remain untouched and strictly tenant-scoped (`D6-B`).

### 9.3 Explicit Cross-Tenant Repository Allowlist (Point 6 / `Rev-4`)

Registering `RecordingShare`, `RecordingView`, and `RecordingAccessRequest` in `PLATFORM_GLOBAL_MODELS` (`src/core/db/tenant-scope.ts`) is strictly technical metadata because those tables lack a `tenant_id` column. **Only the 6 individual repository methods enumerated below** are permitted to run without binding `actor.tenantId`; every other method in `recording-share.repository.ts` MUST remain tenant-scoped.

| # | Exact Repository Method Name | Why Cross-Tenant Access Is Necessary | Exact Identifiers & Conditions Scoping Lookup | Permitted Service / API Callers |
|---|---|---|---|---|
| 1 | `findRecordingContextByIdForAccess(client, recordingId)` | External email-share recipients (viewers with `tenant_id = NULL` or users of another company) hold only the recording UUID from Email 12.3 (`BR-24`, `Schema_Guides/Schema_meetings`). | Strictly `WHERE r.id = ${recordingId} LIMIT 1` (joined with `meetings` to obtain `tenant_id`, `host_user_id`, `meeting_id`, `title`, `status`, `file_id`, `started_at`, `duration_seconds`). Owning `tenant_id` is then verified against `Q5-A` status before any decision. | `checkRecordingAccess`, `playRecording`, `downloadRecording`, `requestAccess` |
| 2 | `findActiveSharesForRecording(client, recordingId, now)` | Evaluates whether the authenticated viewer matches an active share on the target recording regardless of viewer tenant. | Strictly `WHERE recording_id = ${recordingId} AND revoked_at IS NULL AND (expires_at IS NULL OR expires_at > ${now})`. | `checkRecordingAccess` (called by `playRecording`, `downloadRecording`, `requestAccess`, and future Viewer Accounts export) |
| 3 | `hasEligibleAttendanceForAccess(client, meetingId, userId)` | Checks `all_attendees` eligibility for an authenticated user (who may have attended from an external account/viewer account) after an active `all_attendees` share is found. | Strictly `WHERE meeting_id = ${meetingId} AND user_id = ${userId}` with `NOT EXISTS (meeting_id = ${meetingId} AND user_id = ${userId} AND kicked_at IS NOT NULL)` (`RQ-2-A`). `userId` comes exclusively from authenticated `req.ctx.actor.userId` (or `checkRecordingAccess` caller). | `checkRecordingAccess` |
| 4 | `insertRecordingView(client, data)` | Records an authorized playback/download URL issuance (`FR-REC-18`) for an external viewer (`tenant_id = NULL`) or cross-company user. | Append-only `INSERT INTO recording_views (recording_id, share_id, user_id, action, created_at)` bound to verified `(recordingId, shareId, actor.userId)`. Never reads other tenants' rows. | `playRecording`, `downloadRecording` (strictly after `checkRecordingAccess` allowed AND `getRecordingSignedUrl` succeeded) |
| 5 | `hasPendingAccessRequest(client, recordingId, userId)` & `createAccessRequest(client, data)` | Allows an unauthorized signed-in viewer/external user to see `hasPendingRequest` on Screen `7.4` (`Q3-A`) and submit a `pending` access request (`UC-03`). | Strictly `WHERE recording_id = ${recordingId} AND user_id = ${userId} AND status = 'pending'` / `INSERT (id, recording_id, user_id, status='pending')` using authenticated `actor.userId` only. Never exposes other users' requests. | `hasPendingAccessRequest`: `playRecording`, `downloadRecording` (on denial only), `requestAccess`; `createAccessRequest`: `requestAccess` only |
| 6 | `linkViewerSharesByEmail(client, userId, normalizedEmail)` | Populates `recording_shares.viewer_user_id` when a user signs in with a verified email that was shared across any tenant (`Schema Lessons` `recording_shares`). | Strictly `UPDATE recording_shares SET viewer_user_id = ${userId} WHERE audience = 'email' AND email = ${normalizedEmail} AND viewer_user_id IS NULL`. Invoked ONLY when `user.emailVerifiedAt !== null` and `normalizedEmail = normalizeEmail(user.email)`. | `identity/auth` verified-email sign-in hook (`wire-identity-deps.ts`) and lazy self-heal inside `checkRecordingAccess` / `playRecording` / `downloadRecording` |

### 9.4 Signed URL Hygiene, Audit Log & Rate Limiting
- **Email 12.3 & Signed URLs (`RQ-5-A`, Point 11):** Email 12.3 carries ONLY `${FRONTEND_URL}/recordings/:id`. Short `300s` signed URLs are returned solely on authorized `/play` / `/download` responses and never written to logs, `audit_log`, or `notifications`. Revocation immediately blocks all subsequent `/play` & `/download` requests, while already-issued URLs remain valid up to 300s (`RQ-5-A`).
- **Audit Log (`BR-21`):** Written inside committing transactions for `recording.shared`, `recording.share_updated`, `recording.share_revoked`, `recording.access_request_approved`, `recording.access_request_denied`.
- **Rate Limiting:** `rateLimitByUser` (`10 / 15m`, prefix `rec-access-req`) on `POST /api/v1/recordings/:id/access-requests`.

---

## 10. Concurrency Risks, Invariants, Locking, Constraints, and Retry Strategy

### 10.1 Lock Hierarchy Compliance
- **Global `L1`–`L8`:** Zero locks acquired on `domains`, `storage_pools`, `distribution_groups`, `mailboxes`, `users`, or `*_state`.
- **Module Sub-Order (Strict Everywhere):** **`R1 recordings (FOR UPDATE)` → `R2 recording_access_requests (FOR UPDATE)` → `R3 recording_shares (FOR UPDATE, sorted by `(audience, email ?? '')`)`**.
- **Nested Helper Invariant:** `upsertShareInTx` NEVER acquires `R1` or `R2`; callers MUST already hold `R1` (and `R2` when approving an access request).

### 10.2 Per-Operation Concurrency & Atomicity Matrix

| Operation | Invariant Protected | Locks Acquired (Exact Order) | DB Constraints | Failure / Conflict / Retry Policy |
|---|---|---|---|---|
| `POST /shares` (single & bulk) | Whole bulk request commits atomically or rolls back completely; unique `(recording_id, audience, email)` & single row per `all_attendees`/`all_company` despite MySQL `NULL != NULL`. | `R1 recordings` (`lockRecordingForOwner`) → `R3 recording_shares` (`lockShareByTargetForOwner`, sorted lexicographically by normalized email). | `CHECK` email-required; `UNIQUE (recording_id, audience, email)`. | Deduplicates normalized emails within request; all-or-nothing single TX; `P2002`/`1062` mapped defensively to `409`; post-commit notifications never roll back TX. |
| `PATCH /shares/:shareId` | Cannot modify a revoked share; tri-state `expiresAt` preserved atomically. | `R1 recordings` → `R3 recording_shares` (`lockShareByIdForOwner`). | `CHECK` email-required. | Returns `409 RECORDING_SHARE_REVOKED` if `revoked_at IS NOT NULL`. |
| `DELETE /shares/:shareId` | Immediately blocks next authorization check; idempotent repeat revoke. | `R1 recordings` → `R3 recording_shares` (`lockShareByIdForOwner`). | — | `revoked_at = COALESCE(revoked_at, NOW(3))`; safe idempotent `200`. |
| `POST /access-requests` | Max 1 `pending` request per `(recording_id, user_id)`; zero side effects when already granted. | Pre-check via `checkRecordingAccess` (`409 RECORDING_ACCESS_ALREADY_GRANTED`); then single-row `INSERT` (no parent `FOR UPDATE`). | `VIRTUAL pending_key` + `UNIQUE (pending_key)`. | Maps `P2002`/`1062` to `409 RECORDING_ACCESS_REQUEST_ALREADY_PENDING`. No blind retry. |
| `POST /access-requests/:requestId/approve` | Atomic `pending -> approved` + pre-mutation share-state classification (`none \| active \| expired \| revoked`, `revoked` precedence) + capture of `prevRevokedAt`/`prevExpiresAt` + email share create/reactivate in **one TX**; no double-approve or approve-after-deny. | `R1 recordings` → `R2 recording_access_requests` → `R3 recording_shares`. | `UNIQUE (recording_id, audience, email)` + `VIRTUAL pending_key`. | Conditional `UPDATE ... WHERE status = 'pending'` (`affected === 1`, else `409 RECORDING_ACCESS_REQUEST_NOT_PENDING`). State and pre-mutation timestamps captured using single TX `now` BEFORE modifying `expires_at`/`revoked_at` (`Rev-8`, `RQ-7-A`). Any share error rolls back entire TX; post-commit notification failure never rolls back TX. |
| `POST /access-requests/:requestId/deny` | Single terminal transition `pending -> denied`. | `R1 recordings` → `R2 recording_access_requests`. | `VIRTUAL pending_key` becomes `NULL` (allowing future request). | Conditional `UPDATE ... WHERE status = 'pending'` (`affected === 1`, else `409`). |
| `GET /play` & `GET /download` | No unlogged signed URL; no phantom log on signing failure; fresh revocation check. | None (fresh DB read + pure signing + single-row append-only `INSERT INTO recording_views`). | `recording_views` FKs. | Signing fails → `0` DB writes; DB insert fails → URL never returned. |
| `linkViewerSharesByEmail` | Idempotent `viewer_user_id` backfill on verified login. | Single-statement `UPDATE recording_shares ... WHERE viewer_user_id IS NULL`. | `viewer_user_id` FK (`SET NULL`). | Best-effort `try/catch`; lazy backfill on first `/play` heals any transient miss. |

---

## 11. Error Handling, Logging, and Notification Semantics

- **Errors:** All domain errors use `AppError` + registered bilingual codes (`ar`/`en`) in unified `{ code, message, details }` envelope.
- **Logging:** Structured Pino logs include only IDs, `requestId`, `action`, `audience`, and error classes — never signed URLs, cookies, or rendered email bodies.
- **Email 12.3 (`recording.shared`) Rules & Best-Effort Semantics (`Q2-A`, `RQ-2-A`, `RQ-3-A`, amended `RQ-6-A`, `RQ-7-A`):**
  - **Notification Policy Matrix (`RQ-6-A` / `RQ-7-A`):**

    | Share operation/state | Send Email 12.3? |
    |---|---|
    | Creating a new email share | **Yes** |
    | Reactivating a revoked email share (`revoked_at IS NOT NULL`) | **Yes** |
    | Reactivating an expired email share (`revoked_at IS NULL && expires_at IS NOT NULL && expires_at <= now`) | **Yes** |
    | Updating an already-active email share | **No** |
    | Repeating `POST`/`PATCH` for an already-active share | **No** |
    | Access approval that creates/reactivates an eligible email share | **Yes**, according to the applicable new / revoked / expired case (never if already active) |

    *(For `audience = 'all_attendees'`, the same create / revoked-reactivation / expired-reactivation transitions notify distinct eligible non-kicked active verified attendees excluding `host_user_id`; for `audience = 'all_company'`, Email 12.3 is **never** sent and `notified_at = NULL`. Never introduce a separate approval-confirmation email.)*
  - **Pre-mutation state precedence:** Using the single transaction `now` timestamp, `revoked` (`revoked_at IS NOT NULL`) **always takes precedence** over `expired` (`revoked_at IS NULL && expires_at IS NOT NULL && expires_at <= now`). A revoked share with a past `expires_at` is classified strictly as `revoked`, never `expired`.
  - **Stage 2 post-commit call path:** Inside `withTransaction` (`createShares` / `approveAccessRequest` in `recording-share.service.ts`), lock the target share row, capture `prevRevokedAt` and `prevExpiresAt`, classify the pre-mutation state (`none | active | expired | revoked`), execute `upsertShareInTx`, and return `{ share, notificationTrigger, prevRevokedAt, prevExpiresAt }` out of the transaction. Strictly **after** commit, `recording-share.service.ts` builds the dedupe key from those pre-mutation values and calls `notify()` per recipient, then updates `recording_shares.notified_at` via `markShareNotifiedForOwner` iff at least one `notify()` call returns `{ queued: true }`.
  - **Template variables:** `owner_name`, `meeting_title`, `meeting_date`, `company_name`, `permission_label`, `expiry_clause` (`""` when no expiry), `recording_url` (`${FRONTEND_URL}/recordings/${recordingId}`).
  - **Three distinct deterministic deduplication keys (`RQ-3-A`, `RQ-6-A`, `RQ-7-A`):**
    1. **New share:** `recording-shared:${share.id}:${normalizedEmail}`
    2. **Revoked-share reactivation:** `recording-shared:${share.id}:re:${prevRevokedAt.toISOString()}:${normalizedEmail}` (built from pre-mutation `prevRevokedAt`)
    3. **Expired-share reactivation:** `recording-shared:${share.id}:exp:${prevExpiresAt.toISOString()}:${normalizedEmail}` (built strictly from pre-mutation non-null `prevExpiresAt`, never from the updated row; never reuses the new-share or `:re:` key; never triggered when pre-mutation state was `active`)
  - **Per-recipient queueing, `notified_at`, and `RQ-6-A` best-effort semantics (documented per §2.3):**
    - Each recipient has an independent `notifications` record and BullMQ job (`queues.notifications`).
    - A successful `notify()` queue operation (`{ queued: true }`) does **not** prove the email was delivered.
    - `recording_shares.notified_at` is updated to `NOW(3)` via `markShareNotifiedForOwner` strictly when `notify()` returns `{ queued: true }` for **at least one** notification message. It remains strictly an **aggregate indicator** that at least one notification was successfully queued — it does **not** prove that all intended recipients were queued (partial fan-out is possible) or that any email was delivered or read.
    - Existing BullMQ retry configuration (`attempts: 5`) provides **5 total processing attempts (1 initial attempt + up to 4 retries)** per recipient with exponential backoff (`1000ms` base).
    - Notifications that fail to enqueue (`enqueue_failed`) or reach terminal `notifications.status = 'failed'` after exhausting all 5 total processing attempts are **not** automatically recovered or retried by this feature; no resend endpoint, new tables, columns, queues, or recovery mechanisms are added (`RQ-6-A`).
    - Existing BullMQ failed-job replay must **not** be described as a recovery mechanism unless the notification record is also transitioned back to a processable (`status = 'queued'`) state (`notification.jobs.ts` L149).
    - This delivery limitation affects notification delivery only and must **never** revoke, roll back, or otherwise change an already-created recording share or approved access request.
- **Owner Access-Request Notification (`recording.access_requested`, `Q4-A`):**
  - Dispatched strictly post-commit via `notify()` on `"in_app"` and `"email"` channels in isolated `try/catch` ONLY when a new `pending` request row was committed (never on `409 RECORDING_ACCESS_ALREADY_GRANTED` or `409 RECORDING_ACCESS_REQUEST_ALREADY_PENDING`).
  - Deterministic `dedupeKey: "recording-access-request:${request.id}"` (independently hashed per channel by `notify()`).

---

## 12. Automated Testing Strategy & Verification Boundaries

### 12.1 Stage 2 Offline Jest Tests (Permitted Without DB/Prisma Execution)
1. **`recording-share.service.test.ts`:**
   - **Core Requirement 13 scenarios:** share by email (case/whitespace normalized) → verified user plays; another email → `403` (zero metadata); unverified matching email → `403` & no `viewer_user_id` link; revoke → next `/play` & `/download` refused; expired → refused; view-only → `/download` refused (`403 RECORDING_DOWNLOAD_NOT_ALLOWED`); `view_download` → `/play` (`inline`) & `/download` (`attachment`) allowed; owner MP4 download (subject to account/tenant/recording availability checks, `share_id = NULL`); `all_company` dynamic membership (`RQ-1-A`: active & newly hired same-tenant company users play, disabled/deleted employees refused, other tenant & viewer refused); `all_attendees` (`RQ-2-A`: attended user with `left_at` set plays, rejoining duplicate rows get 1 Email 12.3, host excluded from Email 12.3, kicked user with `kicked_at IS NOT NULL` excluded from BOTH access & Email 12.3 even with another non-kicked row, guest `user_id = NULL` & non-attendee refused); approved request → requester plays; denied request → still refused; second pending request → `409`; one `recording_views` row per play & per download; `FR-REC-20` zero Drive/storage writes.
   - **Owner availability & tenant-status tests (`Q5-A`, `Rev-5`):** Recording owner denied when owning tenant is `suspended`/`cancelled`/`deleted`/`blocked` (`403 RECORDING_UNAVAILABLE`), when owner user is disabled/deleted, when recording is `processing` (`409 RECORDING_NOT_READY`), or when Drive file is trashed/missing (`404 RECORDING_FILE_UNAVAILABLE`).
   - **Access Request Already Granted (`Rev-1`):** User with active `email`/`all_attendees`/`all_company` share AND recording owner both receive `409 RECORDING_ACCESS_ALREADY_GRANTED`, asserting 0 request rows created, 0 `notify()` calls, and 0 share mutations.
   - **PATCH Tri-State Expiry (`Rev-2`):** Omitted `expiresAt` preserves existing `expires_at`; explicit `expiresAt: null` clears `expires_at` to `NULL`; non-null future `expiresAt` updates `expires_at`; `PATCH` never sends Email 12.3.
   - **Bulk Share Atomicity, Deduplication & Status (`Rev-3`):** Bulk `emails` deduplicates case-variants within request; failure on 2nd item rolls back entire TX (0 persisted items, 0 notifications); all-new returns `allCreated: true` (`201`); mix of new + updated/reactivated returns `allCreated: false` (`200`); notification failure post-commit does not roll back shares.
   - **Email 12.3 Send/No-Send, Three Distinct Dedupe Keys, `notified_at` & `RQ-6-A` / `RQ-7-A` Best-Effort:**
     - New email share sends Email 12.3 with existing new-share dedupe key `recording-shared:${share.id}:${normalizedEmail}`.
     - Revoked email share reactivation (`POST /shares` and `approve`) sends Email 12.3 with existing revoked-reactivation dedupe key `recording-shared:${share.id}:re:${prevRevokedAt.toISOString()}:${normalizedEmail}` (built from pre-mutation `prevRevokedAt`).
     - Expired email share reactivation (`POST /shares` and `approve`, where `revoked_at IS NULL && expires_at IS NOT NULL && expires_at <= now`) sends Email 12.3 with the new `:exp:` dedupe key `recording-shared:${share.id}:exp:${prevExpiresAt.toISOString()}:${normalizedEmail}` built strictly from the original pre-mutation `prevExpiresAt` (not the updated `NULL` or new expiry).
     - Expired-reactivation dedupe key is deterministic for the same share ID, original expiry timestamp, and normalized email (e.g., mixed-case/whitespace email input produces the exact same key).
     - A revoked share whose old `expires_at` is also in the past (`revoked_at IS NOT NULL && expires_at <= now`) is classified strictly as `revoked` (NOT `expired`) and uses the `:re:${prevRevokedAt.toISOString()}:` key (never `:exp:`).
     - Updating an already-active share (`PATCH` or active-share edit) and repeated `POST`/`PATCH` against an already-active share (or `approve` over an already-active share, or `all_company`) send **0** Email 12.3 notifications.
     - Partial `all_attendees` fan-out (`{ queued: true }` + `{ queued: false }`) sets `notified_at` (aggregate indicator); all `{ queued: false }` or `notify()` throw leaves `notified_at = NULL` without revoking, rolling back, or modifying the committed share or approved access request; `UPDATE notified_at` failure does not fail HTTP response.
   - **BigInt String IDs & Cursors (`Rev-6`):** `recording_views.id` values exceeding `Number.MAX_SAFE_INTEGER` (e.g. `"9007199254740993"`) serialize as exact strings in `GET /views` DTOs and survive cursor encode/decode/repository `BigInt` conversion with zero precision loss.
   - **Access-Request Approval — Expired & Revoked Email Share Reactivation (`Rev-8`, `RQ-7-A`):**
     - Approving an access request when an **expired** `email` share exists (`revoked_at IS NULL, expires_at IS NOT NULL, expires_at <= now, permission = 'view'`) → retains existing share `id`, sets `revoked_at = NULL`, `expires_at = NULL`, `permission = 'view'`, sends Email 12.3 with `:exp:${prevExpiresAt.toISOString()}:` key, and subsequent `/play` succeeds (no stale `403`).
     - Approving an access request when an **expired** `email` share had `permission = 'view_download'` → classifies state as `expired` BEFORE mutation, retains existing share `id`, clears `expires_at = NULL` & `revoked_at = NULL`, resets `permission = 'view'` (does **not** retain `view_download`), sends Email 12.3 with `:exp:${prevExpiresAt.toISOString()}:` key, and subsequent `/download` returns `403 RECORDING_DOWNLOAD_NOT_ALLOWED`.
     - Approving an access request when a **revoked** `email` share exists (including one that previously had `view_download` and/or a past `expires_at`) → classifies state strictly as `revoked` (NOT `expired`) BEFORE mutation, retains existing share `id`, clears `revoked_at = NULL` & `expires_at = NULL`, resets `permission = 'view'` (does **not** retain `view_download`), and sends Email 12.3 with `:re:${prevRevokedAt.toISOString()}:` key.
     - Approving an access request when a **genuinely active** `email` share with `permission = 'view_download'` already exists (`revoked_at IS NULL && (expires_at IS NULL || expires_at > now)`) → retains `permission = 'view_download'` and existing `expires_at` (no downgrade) and sends **0** Email 12.3 notifications.
     - Transaction rollback when `upsertShareInTx` fails → request stays `pending`, share remains untouched, and 0 notifications are queued.
   - **Multi-Share Download Authorization & Exact `share_id` Selection (`Rev-9`):**
     - Multiple active shares coexisting (`email: view` + `all_company: view_download`, tested in both DB return orders `[email, all_company]` and `[all_company, email]`) → `checkRecordingAccess` returns `canDownload: true`, `viewShareId: emailShare.id`, `downloadShareId: companyShare.id`; `GET /download` succeeds and inserts `recording_views` with `action = 'download'` and `share_id = companyShare.id` (never `emailShare.id`); `GET /play` inserts `action = 'view'` and `share_id = emailShare.id`.
     - Multiple active shares coexisting (`email: view` + `all_attendees: view_download`) → `GET /download` succeeds and records `share_id = attendeesShare.id`.
     - Multiple active shares where ALL grant `view` only (`email: view` + `all_attendees: view` + `all_company: view`) → `checkRecordingAccess` returns `canDownload: false`, `downloadShareId: null`; `GET /download` returns `403 RECORDING_DOWNLOAD_NOT_ALLOWED` with `0` `recording_views` rows inserted.
     - Multiple active `view_download` shares (`email: view_download` + `all_company: view_download`) → deterministic selection (`emailShare.id`) regardless of DB row order.
   - **Point 5, 6, 9, 11, 12 tests:** URL-signing failure → 0 view rows; `insertRecordingView` failure → URL never returned; `300s` TTL asserted (`RQ-5-A`); exact lock order (`R1 → R2 → R3`, sorted emails); `P2002` & MySQL `1062` conflict mapping; cross-tenant owner methods bind `tenantId` (`404`); `linkViewerSharesByEmail` runs strictly for verified emails; historical views/shares/requests render cleanly for soft-deleted users (`RQ-4-A`).
2. **`recording-share.routes.test.ts` (Supertest):**
   - Unauthenticated `401` on every endpoint (`/play`, `/download`, `/shares`, `/views`, `/access-requests`).
   - No public-link route exists; `POST /shares` with `audience: "public"` / `"anyone"` or unknown keys → `422 VALIDATION_FAILED`.
   - HTTP status `201` (all newly created) vs `200` (mixed/updated/reactivated) on `POST /shares`.
   - `PATCH` tri-state `expiresAt` validation (`{ permission }`, `{ expiresAt: null }`, `{ expiresAt: future }`, `{}` → `422`, past date → `422`).
   - Invalid BigInt cursor strings (negative, non-numeric, overflow > 64-bit signed max) → `422 VALIDATION_FAILED`.
   - `requireStatus` guards (`restricted` allows `read-only`, blocks `full`; `suspended`/`cancelled` blocked).
   - Cross-tenant `404` vs same-tenant non-host `403` on all owner-management endpoints; cross-recording `shareId`/`requestId` IDOR `404`; bilingual `ar`/`en` error envelopes.
3. **Permitted Stage 2 Static & Regression Checks:**
   - `npx prisma validate`, `npm run check:circular` (`0` cycles), `npm run typecheck`, `npm run lint`, `npm run build`, and targeted Jest suites (`recording-shares/`, `recordings/`, `auth.service.test.ts`, `recordings.service.test.ts`, `platform.seed.test.ts`).

### 12.2 Explicitly Deferred to Separately Approved Pre-PR Verification Gate (Point 12)
Offline Jest tests **do not** prove real MySQL/InnoDB or Redis behavior. The following checks require explicit separate Pre-PR Verification Gate approval targeting a confirmed non-production MySQL 8.0.16+ & Redis environment:
- `npx prisma migrate deploy` (verifying `VIRTUAL pending_key` + `ON DELETE CASCADE` avoids MySQL Error 3823).
- `npx prisma generate` and `npm run db:seed` (`recording.shared` & `recording.access_requested` templates).
- Real InnoDB verification of `recording_shares_email_required_chk`, `recording_shares_recording_audience_email_uq`, `recording_access_requests_one_pending_uq` (concurrent double `pending` rejected with `1062`; new `pending` allowed after `denied`/`approved`), real parallel `SELECT ... FOR UPDATE` serialization across `R1 → R2 → R3`, real `ON DELETE RESTRICT` / `SET NULL` FK behavior, and real BullMQ `notifications` per-recipient retry/dedupe behavior.

---

## 13. Documentation Deliverables (Stage 2)
- `AGENT/features/meetings-recording-shares/IMPLEMENTATION_REPORT.md` (with all 4 mandatory history sections + explicit offline vs Pre-PR Gate boundary + aggregate `notified_at`, `RQ-6-A` best-effort 5 total attempts [1 initial + up to 4 retries] & non-recovery of terminal `failed` rows, and 300s signed-URL residual window disclosures).
- `AGENT/PR/meetings-recording-shares.md` (10-section PR template, no link to `IMPLEMENTATION_PLAN.md`, explicit out-of-scope note for Desktop Screen `7.3` / Shared With Me).
- `AGENT/features/meetings-recording-shares/HANDOFF.md` (updated 12-section handoff).
- `prisma/README.md` (§34 including `RQ-4-A` FK & `FR-VWR-08` notes).
- `docs/postman/Mail-Real all team.postman.json` (all 11 new endpoints added under Meetings / Cloud Recordings, validated with `JSON.parse`).
- `AGENT/project-context/{API_ARCHITECTURE,DATABASE_ARCHITECTURE,MODULE_DEPENDENCIES,AUTHENTICATION_AND_SECURITY,NOTIFICATIONS}.md`.

---

## 14. Implementation Order and Dependencies (Only After Explicit Stage 1 Approval + Upstream Merge)
1. **Prerequisite Gate (`Q1-A`):** Receive explicit Stage 1 approval of the complete revised plan, verify `feat/meetings-cloud-recordings` has been merged into `origin/main`, fetch `origin/main`, and create `feat/meetings-recording-shares` from fetched `origin/main`.
2. **Schema, Migration & Core Foundations (Prepared Only):** `meetings.prisma`, `identity.prisma`, `20261215120000_meetings_recording_shares/migration.sql`, `prisma/README.md` §34, `tenant-scope.ts`, `test-db.ts`, error codes & `ar`/`en` messages, `platform.seed.ts` templates (`recording.shared`, `recording.access_requested`).
3. **Cross-Module Helpers (Acyclic):** `storage/drive/recordings.service.ts` + `storage/index.ts`; `identity/identity.public.ts` + `identity/index.ts`; `identity/auth/auth.deps.ts` + `auth.service.ts` verified-email login hook.
4. **Recording Shares Sub-Module:** `schemas` → `repository` (14 tenant-scoped owner methods + 6 explicitly allowlisted cross-tenant methods) → `service` → `controller` → `routes` → mount in `meetings.router.ts`, export in `meetings/index.ts`, wire login hook in `wire-identity-deps.ts`.
5. **Automated Tests & Offline Verification:** Implement service + route Jest suites; run permitted offline checks (`prisma validate`, `check:circular`, `typecheck`, `lint`, `build`, Jest).
6. **Documentation & Postman Deliverables:** Update Postman collection (JSON-validated), project-context docs, PR description, `IMPLEMENTATION_REPORT.md`, and `HANDOFF.md`, then stop before any Git commit, push, or database operation.

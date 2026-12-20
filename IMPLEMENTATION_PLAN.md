# Implementation Plan — Workspace API Fixes, Notifications, Recordings & Post-Quantum Cryptography Hardening

**Feature Folder:** `AGENT/features/api-fixes-and-post-quantum-crypto/`  
**Stage:** Stage 1 — Review & Implementation Planning (Updated with Final Q&A Decisions; Awaiting Branch Name & Explicit Stage 2 Approval)  
**Target Base Branch:** `origin/main` (fetched & inspected at `d2c8a24`; local checkout is currently clean on `feat/abuse-fraud-reports` at `4c65c8a` — see §2.1 & §3.3)  
**References:**
- BRD v1.8 §10 (Meetings & Cloud Recordings), §14.3 (Notifications), §16–§17 (Auth & Security), §25 (Account Status Matrix), §26 (Permissions Matrix), §27 (Entitlements)
- Workspace Test PDF Sections 11–15 («عيوب ونواقص»)
- NIST FIPS 203 (ML-KEM), FIPS 204 (ML-DSA), FIPS 205 (SLH-DSA), August 2024
- Schema Lessons & `prisma/README.md` (including §§33–34 recordings/shares, §§41–45 latest `origin/main` migrations)
- Prior reports & context: `AGENT/project-context/*`, `docs/reports/notifications-rendered-content.md`, PR #107 (`b99a807`), PR #110 (`8bd7db4`), PR #111 (`d2c8a24`)

---

## 1. Scope, Requirements, and Acceptance Criteria

### 1.1 Requirements Mapping (Updated with Confirmed Stage 1 Decisions)

| # | Area | Requirement | Current State on `origin/main` (`d2c8a24`) | Confirmed Implementation Plan |
|---|---|---|---|---|
| 1 | Pagination (Q4) | Fix cursor pagination row-drop (`nextCursor` + `skip: 1`) across the **entire repository** (not limited to the 3 originally listed modules), enforcing one consistent contract (`nextCursor` = last item of current page + `skip: 1`) and deterministic `id` tie-breakers. | Full-repo audit found **9 broken occurrences** across `buildPaginatedResult` + 5 callers + 2 manual repos (`mailbox.repository.ts`, `invitation.repository.ts`), plus **2 missing `id` tie-breakers** (`meeting.repository.ts`, `mailbox.repository.ts`). All 6 other `skip: 1` repos and all 20+ keyset-SQL repos are already correct (see full audit in §2.3). | Update `buildPaginatedResult` in `src/core/http/pagination.ts` to return the last returned item's ID; fix manual `nextCursor` bugs in `mailbox.repository.ts` and `invitation.repository.ts`; add deterministic `id` tie-breakers to `meeting.repository.ts` and `mailbox.repository.ts`; leave all verified-correct cursor implementations untouched. |
| 2 | Notifications (Q2-A, Q2-B, Q2-C) | Items return `title`, `body` (**request locale**), and `link` (derived from validated frontend-origin `templateData` URLs, `null` otherwise; no template-key route map fallback); `recording.ready` links to `/meetings/:meetingId/recording?recording=:id`; add `POST /api/v1/notifications/read-all` (`requireStatus("full")`, `{ updatedCount, readAt }`) and `GET /api/v1/notifications/unread-count` (`requireStatus("read-only")`, `{ unreadCount }`). | `notification.inbox.service.ts:52` renders using `item.locale` instead of `ctx.locale`, omits `link`, and lacks `read-all` / `unread-count`. `recording.ready` stores `recording_url = ${WEB_APP_URL}/recordings/${id}` without `meeting_id`. `recording-share.service.ts:2037` omits `tenantId` on `recording.access_requested` `in_app` notify (silently skipped). | Render `title`/`body` using `ctx.locale` (`"en"` vs `"ar"`, fallback `"ar"`); derive `link` strictly from validated configured frontend-origin URLs in `templateData` (`recording_url`, `export_url`, `pay_url`, etc.) → relative `/path?query#hash`, else `null`; update `recording.ready` & `recording.access_requested` to emit `/meetings/:meetingId/recording?recording=:id` (older `recording.ready` rows lacking `meeting_id` safely normalize their stored `/recordings/:id` URL without inventing an ID); add `POST /read-all` and `GET /unread-count`; pass `tenantId` on `recording.access_requested` `in_app`. |
| 3 | Recordings (Q1 Option B, Q3-A, Q3-B) | (a) `/play` logs max 1 view per viewer session backed by DB uniqueness (`session_id` + `VIRTUAL` `view_session_key` UNIQUE index on `recording_views`, no Redis fallback); (b) `GET /api/v1/recordings/:id/summary` (reuses `checkRecordingAccess`, no view logged, no signed URL, `200` with `playable: false` on non-ready states); (c) `GET /api/v1/meetings/:id/recordings/active` (Owner/Admin + Host/Co-host only — NOT all participants; pending confirmation on 2 sub-details in §3.3); (d) `GET /api/v1/recordings/:id/shares` hides revoked shares by default; (e) access-request email links to `/meetings/:meetingId/recording?recording=:id`. | (a) `/play` inserts on every call; `recording_views` has no `session_id`/`view_session_key`; (b) `/summary` does not exist and `findRecordingContextByIdForAccess` lacks `ended_at`/`size_bytes`; (c) `/active` does not exist (though `findActiveByMeetingId` exists); (d) `listSharesForOwner` returns revoked shares by default; (e) `dispatchAccessRequestedOwnerNotifications` builds `/recordings/:id`. | Implement all 5 items; prepare Prisma schema + hand-written additive MySQL 8.0.16+ migration `20261224120000_recording_views_session_dedupe` (NEVER executed in Stage 2; requires Pre-PR Verification Gate). |
| 4 | `GET /api/v1/me` Permissions | Effective `permissions` (`PermissionAction[]`) filtered by role, entitlements, `users.meetings_enabled`, and active products. | **✅ DONE on `origin/main` (PR #107, `b99a807`)** — verified in `src/modules/identity/me/me.permissions.ts`. | Untouched; re-verify existing `me.permissions.test.ts` and `me.routes.test.ts` in Stage 2. |
| 5 | Post-Quantum Inventory | `docs/security/crypto-inventory.md`: one row per cryptographic use (`file`, `purpose`, `algorithm`, `key size`, `key source`, `quantum-safe yes/no`, `action`) covering all search hits + Kashier card token, DKIM, TLS, NIST FIPS 203/204/205 standards without claiming full PQ compliance. | Does not exist on `origin/main` (`docs/security/` has only `route-list.md`). Newly merged PR #110 (`abuse.service.ts` HMAC-SHA256) and Webmail (`message.service.ts` SHA-256) also discovered on `d2c8a24`. | Create complete, verified `docs/security/crypto-inventory.md` covering every actual callsite on `d2c8a24`, accurately classifying Argon2 as non-reversible password hashing and noting DKIM/SMTP/TLS non-PQ status. |
| 6 | Secret Validation (Q5-A) | `env.ts` validates `>= 32` actual decoded key-material bytes (distinguishing hex, Base64/Base64url, and UTF-8) for `JWT_SECRET`, `STAFF_JWT_SECRET`, `SUPPORT_JWT_SECRET`, `ENCRYPTION_KEY`, `SEND_TRACKING_KEYS`, `MEDIA_SERVER_WEBHOOK_SECRET`; rejects weak/dev defaults in Production; documents `crypto.randomBytes(32)` generation; never prints secret values in errors. | `JWT_SECRET`, `STAFF_JWT_SECRET`, `SUPPORT_JWT_SECRET` only check `.min(32)` chars (accepting 32 hex chars = 16B); `MEDIA_SERVER_WEBHOOK_SECRET` checks `.min(16)` and allows dev default in prod; `ENCRYPTION_KEY` checks 64 hex chars without weak-key check in prod; `KASHIER_API_KEY`/`SECRET_KEY` accept placeholders. | Add encoding-aware 32-byte key-material validator + production weak/placeholder secret rejection in `src/config/env.ts` (preserving all existing guards including `isLoopbackHttpUrl`); update `.env.example` and test env fixtures consistently. |
| 7 | JWT Algorithm Pinning | Pin `HS256` on both sign and verify across all JWT files; reject `none`, asymmetric (`RS*`/`ES*`), and unintended HMAC algorithms (`HS384`/`HS512`). | On `origin/main` (`d2c8a24`), **4 files** call `jwt.sign`/`jwt.verify` (`tokens.ts` ×8 pairs incl. `signSessionToken`/`verifySessionToken`, `staff-auth.ts`, `support-token.ts`, `waiting-room.service.ts`) — **none** pin `algorithm`/`algorithms`. | Route all 4 files through centralized `signJwt` / `verifyJwt` (`HS256` pinned) in `src/core/security/crypto.ts`. |
| 8 | Versioned Encryption at Rest | Prefix newly encrypted text & buffers with `v1:` behind one crypto module; transparently decrypt legacy unversioned values (without blindly prepending `v1:` to legacy ciphertext); update `card-token.ts`; buffer decrypt falls back to legacy if `v1:` GCM auth fails. | `encryption.ts` emits unversioned `iv:tag:ct` and `[12B iv][16B tag][ct]`; `card-token.ts` regex only matches unversioned 3-part hex. | Implement versioned `v1:` encryption registry in `src/core/security/crypto.ts`, re-export via `encryption.ts`, and update `card-token.ts` to recognize both `v1:` and legacy formats via `isEncryptedValue()`. |
| 9 | Random Tokens & Lookup Hashes | Newly generated high-entropy tokens (share links, reset, invite, Send API keys) `>= 256` bits from `crypto.randomBytes`; lookup hashes `>= SHA-256`; preserve backward-compatible SHA-256 API-key lookup. | `src/modules/send/api-keys/api-key.service.ts:81` uses `crypto.randomBytes(16)` (128 bits). All other high-entropy tokens (`share-link`, `link-token`, `resetToken`, `meeting` joinToken, `webhook` secret) already use `randomBytes(32)`. | Raise `api-key.service.ts` to `crypto.randomBytes(32).toString("hex")` (256 bits) via `crypto.ts`; preserve existing SHA-256 `api-key-auth.ts` lookup for both legacy 32-hex and new 64-hex keys. |
| 10 | DKIM RSA-3072 & Rotation (Q5-B) | Option A (documentation + local fixture test only): keep RSA, raise new keys to RSA-3072 via centralized helper, write `docs/security/dkim-rotation.md` (4 steps), test locally with `FixtureDnsResolver`; no new DB columns or HTTP rotation endpoints; document non-PQ ecosystem limitation accurately. | 4 inline RSA-2048 `generateKeyPairSync` calls across `domain.service.ts` (×2), `domain-registration.leaf.ts`, `domains.public.ts`. `record-checker.ts` already joins multi-chunk TXT strings and fits RSA-3072 (~584 chars < 1000 cap). | Centralize `generateDkimKeyPair()` (RSA-3072) in `src/core/security/crypto.ts`; update all 3 domain files; write `docs/security/dkim-rotation.md`; add & execute localhost DNS fixture test `dkim-rotation.test.ts`. |
| 11 | No New Dependencies | Zero new npm dependencies; Node.js built-in `node:crypto` + existing deps only. | Uses `node:crypto`, `jsonwebtoken`, `argon2`. | Zero `package.json` dependency changes. |
| 12 | Permission Names | Exact `PermissionAction` names only; no new names. | **✅ DONE on `origin/main` (PR #107, `b99a807`)**. | Preserved untouched. |

### 1.2 Acceptance Criteria Verification Plan

1. **`limit=1` over N rows returns exactly N distinct rows** — Jest tests proving `limit=1` across `N` rows (including tied sort timestamps, empty pages, final pages) returns `N` distinct rows without drops or duplicates across `buildPaginatedResult`, notifications, support (customer & staff), contacts, domains, meetings, mailboxes, and pending invitations.
2. **`recording.ready` shows readable text in `ar` and `en`** — Jest tests on `GET /api/v1/notifications` with `Accept-Language: ar` and `en` proving request-locale rendering and valid `link`.
3. **Refreshing the player does not raise the view count** — Deterministic tests proving concurrent `/play` calls and repeated refreshes for the same `sessionId` persist at most 1 view (handled via DB unique-constraint conflict on `view_session_key`), distinct `sessionId`s each log a view, legacy rows (`session_id = NULL`) remain unaffected, and `/summary` logs 0 views.
4. **✅ DONE on `origin/main` (PR #107):** Trial member with meetings off gets `["mail.own"]`; owner gets all plan-allowed actions.
5. **✅ DONE on `origin/main` (PR #107):** Included actions pass `requireRole` + entitlement checks; excluded actions are refused.
6. **`docs/security/crypto-inventory.md` lists every actual use** found across `src/` for `createCipheriv`, `createDecipheriv`, `createHmac`, `createHash`, `randomBytes`, `jwt.sign`, `jwt.verify`, `generateKeyPair`, `argon2`, `hkdf`, `randomInt`, plus Kashier card token, DKIM, and TLS.
7. **App refuses to start with a 16-byte `JWT_SECRET` or `ENCRYPTION_KEY`** (raw 16-byte string, 32-hex-char 16-byte string, or 22-char base64url 16-byte string) and rejects weak/dev secrets in Production — verified in `src/config/env.test.ts`.
8. **Pre-change encrypted value still decrypts after change** — tests covering legacy text (`iv:tag:ct`), legacy buffer (`[12B iv][16B tag][ct]`, including adversarial legacy buffer whose random IV starts with ASCII `"v1:"`), and legacy Kashier card tokens.
9. **`jwt.verify` rejects tokens signed with another algorithm** — tests across all 4 JWT files rejecting `HS384`, `HS512`, `alg: "none"`, and `RS256`.
10. **DKIM rotation steps written and tried once on localhost with the DNS fixture** — `docs/security/dkim-rotation.md` + `dkim-rotation.test.ts` verified locally against `FixtureDnsResolver`.
11. **Tests for every change** — full offline unit, route, concurrency, authorization, tenant-isolation, and backward-compatibility coverage; real MySQL migration + DB uniqueness verification documented for the separately approved Pre-PR Verification Gate.

---

## 2. Review Findings, Full Pagination Audit & Q3-A Authorization Findings

### 2.1 Repository & Git Continuity State (Verified on `2026-12-20`)
- **Current checked-out branch:** `feat/abuse-fraud-reports` at `4c65c8a` (`origin/feat/abuse-fraud-reports`, merged into `main` via PR #110 `8bd7db4`).
- **Working tree:** Clean (`git status --short --branch` shows `## feat/abuse-fraud-reports...origin/feat/abuse-fraud-reports` with zero modified/untracked tracked files; `AGENT/` is gitignored).
- **Fetched `origin/main`:** Successfully fetched `7c86895..d2c8a24` (`Merge pull request #111 from metasoftware-2030/feat/personal-api-gaps-and-auth-fixes`).
- **Webmail merge verified:** `src/modules/mail/messages/` is present on `origin/main` (`d2c8a24`).
- **Existing stashes:** All 11 pre-existing stashes (`stash@{0}`..`stash@{10}`) remain intact and untouched.
- **Changes landed on `origin/main` (`874c297..d2c8a24`) relevant to this task:**
  - `src/core/auth/tokens.ts` now owns `signSessionToken` and `verifySessionToken` (`auth.service.ts`, `otp.service.ts`, `personal.service.ts` no longer call `jwt.sign`/`jwt.verify` directly — reducing JWT callsites to 4 files).
  - `src/config/env.ts` added `isLoopbackHttpUrl` check for `PAYMENT_PROVIDER=fake` (must be preserved).
  - `src/modules/platform/abuse/abuse.service.ts:39` added `createHmac("sha256", env.ENCRYPTION_KEY)` for `ip_hash` and `src/modules/mail/messages/message.service.ts:47` added `createHash("sha256")` (both will be documented in `docs/security/crypto-inventory.md`).
  - Latest migrations on `origin/main` are `20261223120000_abuse_reports` and `20261223120000_user_session_refresh_version` (`prisma/README.md` §§44–45).

### 2.2 Q3-A Authorization Investigation Findings (`GET /api/v1/meetings/:id/recordings/active`)
Inspected `src/core/auth/permissions.ts`, `src/core/auth/require-role.ts`, `src/modules/meetings/meetings/meeting.routes.ts`, `meeting.service.ts` (`getAuthorizedMeeting`), `src/modules/meetings/participants/participant.routes.ts`, `participant.service.ts` (`assertHostOrCoHost`), `src/modules/meetings/recordings/recording.routes.ts`, and `recording.service.ts` (`estimateRecording`, `startRecording`, `stopRecording`, `getRecordingDetail`):

1. **What `requireRole(...)` actually enforces:**
   - In `PERMISSIONS_MATRIX` (`src/core/auth/permissions.ts:50-112`), **all 5 company roles** (`owner`, `admin`, `billing`, `developer`, `member`) possess `mail.own`, `meetings.create`, and `meetings.record`.
   - Therefore, `requireRole("mail.own")` (or `requireRole("meetings.record")`) **does NOT authorize Hosts or Co-hosts** — it only enforces the Viewer Account boundary (`FR-VWR-05`), rejecting viewer accounts (`role = null`) with `403 FORBIDDEN`.
2. **Existing service-layer patterns in `src/modules/meetings/`:**
   - **Pattern A — Meeting Read (`GET /api/v1/meetings/:id`, `meeting.service.ts:642-666` `getAuthorizedMeeting`):**
     - Route guards: `requireAuth` → `requireStatus(...)` → company-role check (rejects viewers only; does NOT check `recording.enabled` or `users.meetings_enabled`).
     - Service check: tenant-scoped lookup (`404` if missing/cross-tenant), then permits `role === "owner" || role === "admin" || meeting.hostUserId === userId || meeting.coHosts.some(c => c.userId === userId)`. Denies other same-tenant members with **`404 NOT_FOUND`**.
   - **Pattern B — Room Recording Control (`GET .../recordings/estimate`, `POST .../recordings`, `POST .../:recordingId/stop`, `recording.routes.ts:27-51` & `recording.service.ts:774-837`):**
     - Route guards: `requireAuth` → `requireStatus("full")` → `requireRole("meetings.record")` (plus `requireEntitlement("recording.enabled")` on estimate/start).
     - Service check: calls `assertMeetingsEnabledForRole(tenantId, userId, role)` (requires `users.meetings_enabled = true` for `billing`/`developer`/`member`; `owner`/`admin` exempt), loads `findMeetingWithCoHosts(tenantId, meetingId)` (`404` if missing/cross-tenant), then permits `meeting.hostUserId === userId || meeting.coHostUserIds.includes(userId)` (rejects non-host/non-co-host — including `owner`/`admin` — with **`403 FORBIDDEN`**).
   - **Pattern C — Recording Library Detail (`GET /api/v1/recordings/:id`, `recording.routes.ts:69-75` & `recording.service.ts:2426-2447`):**
     - Route guards: `requireAuth` → `requireStatus("read-only")` → `requireRole("mail.own")` (no `recording.enabled` or `users.meetings_enabled` gate).
     - Service check: `owner`/`admin` see all same-tenant recordings; other company roles see only recordings of meetings they host (`404` otherwise).
3. **Conclusion & Pending Confirmation (see §3.3 Q3-A):**
   - Existing primitives **can** cleanly express the approved scope (`owner`/`admin` + meeting `host` + meeting `co-host`; rejecting viewers and ordinary `MeetingParticipant`s) without modifying `PermissionAction` or weakening any unrelated route:
     - Route middleware: `requireAuth` → `requireStatus("read-only")` → `requireRole("mail.own")` (strictly viewer-exclusion guard, matching `participant.routes.ts:25` and `recording.routes.ts:64`).
     - Service check: `findMeetingWithCoHosts(tenantId, meetingId)` (`404` if missing/cross-tenant), then authorize iff `role === "owner" || role === "admin" || meeting.hostUserId === userId || meeting.coHostUserIds.includes(userId)`.
   - **Pending user confirmation on two specific details where Pattern A and Pattern B diverge:**
     1. Whether non-owner/admin Host/Co-host callers must also pass `assertMeetingsEnabledForRole` (`users.meetings_enabled = true`) on this read-only endpoint (recommended: **No** — allow host/co-host read even if flag changed mid-meeting).
     2. Whether an unauthorized same-tenant non-admin/non-host/non-co-host caller should receive **`403 FORBIDDEN`** (consistent with sibling `/meetings/:id/recordings/estimate` & `/stop`) or **`404 NOT_FOUND`** (consistent with `GET /meetings/:id` & `GET /recordings/:id`).

### 2.3 Full-Repository Pagination Audit (`origin/main` @ `d2c8a24`)

Every cursor-paginated implementation across `src/` was inspected against `origin/main` (`d2c8a24`):

#### A. Defective Implementations — Will Be Fixed (9 sites)
| # | File & Method | Current Bug | Current `orderBy` | Planned Fix |
|---|---|---|---|---|
| 1 | `src/core/http/pagination.ts` (`buildPaginatedResult`) | Pops `(limit + 1)`th row and returns `nextItem.id` as `nextCursor`, while all callers use `skip: 1` (drops 1 row/page). | N/A (helper) | Pop extra row, then set `nextCursor = items[items.length - 1]?.id ?? null`. |
| 2 | `src/modules/platform/notifications/notification.repository.ts` (`listForUser`) | Calls `buildPaginatedResult` with `cursor: { id }, skip: 1`. | `[{ createdAt: "desc" }, { id: "desc" }]` (deterministic) | Fixed via #1; verify with `limit=1` test. |
| 3 | `src/modules/platform/support/support.repository.ts` (`listTickets`) | Calls `buildPaginatedResult` with `cursor: { id }, skip: 1`. | `[{ createdAt: "desc" }, { id: "desc" }]` (deterministic) | Fixed via #1; update stale comment on line 129; add `limit=1` test. |
| 4 | `src/modules/platform/support/support.repository.ts` (`listTicketsForStaff`) | Calls `buildPaginatedResult` with `cursor: { id }, skip: 1`. | `[{ firstResponseDueAt: "asc" }, { id: "asc" }]` (deterministic) | Fixed via #1; add `limit=1` test. |
| 5 | `src/modules/mail/contacts/contact.service.ts` (`list`) | Calls `buildPaginatedResult` with `cursor: { id }, skip: 1`. | `[{ name: "asc" }, { id: "asc" }]` (deterministic) | Fixed via #1; add `limit=1` test. |
| 6 | `src/modules/domains/domains/domain.repository.ts` (`listDomains`) | Calls `buildPaginatedResult` with `findArgs.cursor = { id }; findArgs.skip = 1`. | `[{ createdAt: "desc" }, { id: "desc" }]` (deterministic) | Fixed via #1; add `limit=1` test. |
| 7 | `src/modules/meetings/meetings/meeting.repository.ts` (`listForTenant`) + `meeting.service.ts` (`listMeetings`) | Calls `buildPaginatedResult` with `findArgs.cursor = { id }; findArgs.skip = 1` **AND** lacks unique tie-breaker in `orderBy`. | `{ startsAt: dir }` (**non-unique!**) | Fixed via #1 **AND** change `orderBy` to `[{ startsAt: dir }, { id: dir }]`; add tied-timestamp `limit=1` test. |
| 8 | `src/modules/mail/mailboxes/mailbox.repository.ts` (`list`) | Manual `const nextItem = items.pop(); nextCursor = nextItem?.id ?? null` with `skip: 1` **AND** lacks unique tie-breaker in `orderBy`. | `{ createdAt: "desc" }` (**non-unique!**) | Set `nextCursor = items[items.length - 1]?.id ?? null` (or delegate to `buildPaginatedResult`) **AND** change `orderBy` to `[{ createdAt: "desc" }, { id: "desc" }]`; add tied-timestamp `limit=1` test. |
| 9 | `src/modules/identity/invitations/invitation.repository.ts` (`listPending`) | Manual `const nextItem = items.pop(); nextCursor = nextItem ? nextItem.id : null` with `findArgs.skip = 1`. | `{ id: "asc" }` (deterministic) | Change to `items.pop(); nextCursor = items[items.length - 1]?.id ?? null` (or delegate to `buildPaginatedResult`); add `limit=1` test. |

#### B. Verified-Correct `skip: 1` Implementations — Intentionally Left Unchanged (6 sites)
| File & Method | Verified Semantics | Technical Reason Left Unchanged |
|---|---|---|
| `src/modules/identity/users/user.repository.ts` (`list`) | `findArgs.cursor = { id }; findArgs.skip = 1`; `items.pop(); nextCursor = items.at(-1)?.id ?? null`; `orderBy: { id: "asc" }`. | Already returns last item of current page + `skip: 1` with unique PK order. |
| `src/modules/identity/staff/staff.repository.ts` (`list`) | `findArgs.cursor = { id }; findArgs.skip = 1`; `items.pop(); nextCursor = items.at(-1)?.id ?? null`; `orderBy: { id: "asc" }`. | Already returns last item of current page + `skip: 1` with unique PK order. |
| `src/modules/catalog/sales-leads/sales-lead.repository.ts` + `sales-lead.service.ts` | `cursor: { id }, skip: 1`; `nextCursor = hasMore ? items[items.length - 1]?.id ?? null : null`; `orderBy: [{ createdAt: "desc" }, { id: "desc" }]`. | Already returns last item of current page + `skip: 1` with deterministic tie-breaker. |
| `src/modules/mail/aliases/alias.repository.ts` (`list`) | `cursor: { id }, skip: 1`; `items.pop(); nextCursor = items[items.length - 1]?.id ?? null`; `orderBy: [{ createdAt: "desc" }, { id: "desc" }]`. | Already returns last item of current page + `skip: 1` with deterministic tie-breaker. |
| `src/modules/mail/groups/group.repository.ts` (`list`) | `cursor: { id }, skip: 1`; `items.pop(); nextCursor = items[items.length - 1]?.id ?? null`; `orderBy: [{ localPart: "asc" }, { id: "asc" }]`. | Already returns last item of current page + `skip: 1` with deterministic tie-breaker. |
| `src/modules/personal/reserved-names/reserved-name.repository.ts` (`list`) | `cursor: { name }, skip: 1`; `nextCursor = hasNext ? items[items.length - 1]?.name ?? null : null`; `orderBy: { name: "asc" }`. | Already returns last item of current page + `skip: 1` with unique PK (`name`). |

#### C. Verified-Correct Keyset (`WHERE <` / `WHERE >`) Implementations — Intentionally Left Unchanged (25+ sites)
All other paginated lists use strict SQL/Prisma keyset predicates (`<` / `>` on unique `(sortCol, id)` or monotonic `id`) paired with `last = page[page.length - 1]` and never use `skip: 1`:
- `billing`: `invoice.repository.ts`/`invoice.service.ts`, `wallet.repository.ts`/`wallet.service.ts`, `reconciliation.repository.ts`, `refund.repository.ts`
- `catalog`: `custom-offer.repository.ts`/`custom-offer.service.ts` (`id < cursor`, `id DESC`)
- `identity`: `audit.repository.ts`, `support-access.repository.ts`
- `mail`: `fake.mail-server.ts` (Webmail messages: `(date, id)` strict `<` keyset)
- `meetings`: `recording.service.ts` (`startedAt, id`), `recording-share.service.ts` (`views`, `access-requests`, `shared-with-me`)
- `platform`: `abuse.repository.ts` (`created_at, id`), `admin.repository.ts`, `overview.service.ts`, `team-alert.repository.ts`, `content.repository.ts` (incidents, announcements, KB), `export.repository.ts` (`id < cursor`, `id DESC`)
- `send`: `credit.service.ts`, `event.service.ts`, `ip-pool.service.ts`, `suppression.service.ts`, `template.service.ts`, `health.service.ts`, `review-queue.service.ts`, `webhook.service.ts`
- `storage`: `drive.service.ts`, `drive-limits.service.ts`, `sharing.repository.ts`/`sharing.service.ts` (`id > cursor`, `id ASC`)

---

## 3. Confirmed Requirements, Proposed Decisions, and Remaining Questions

### 3.1 Authoritative Confirmed Decisions (Locked — Do Not Reopen Without Technical Incompatibility)
- **Q1 — Option B (Database-Level Uniqueness):** Add nullable `session_id CHAR(36)` + `VIRTUAL` generated column `view_session_key VARCHAR(73)` (`IF(action = 'view' AND session_id IS NOT NULL, CONCAT(recording_id, ':', session_id), NULL)`) + `UNIQUE INDEX recording_views_one_view_per_session_uq (view_session_key)` on `recording_views`. Database is the sole concurrency guard (no check-then-insert, no Redis fallback). Handle unique-constraint conflict cleanly as already-recorded view. Legacy rows keep `session_id = NULL`. Migration prepared only in Stage 2; requires separately approved Pre-PR Verification Gate before execution.
- **Q2-A — Notification `link` from `templateData`:** Extract from known URL fields (`recording_url`, `export_url`, `pay_url`, etc.), strictly validate against the configured frontend origin before normalizing to a relative frontend path (`/path?query#hash`), and return `null` when missing or external/invalid. No template-key route map fallback.
- **Q2-B — `recording.ready` Link:** Use `/meetings/:meetingId/recording?recording=:id` using trusted IDs (`meeting_id` + `recording_id` / `recording_url` built by `recording.service.ts`). Legacy `recording.ready` notifications lacking `meeting_id` safely normalize their stored frontend-origin `/recordings/:id` URL without inventing a `meetingId` (or `null` if invalid). `recording.access_requested` uses the same `/meetings/:meetingId/recording?recording=:id` route (and fixes missing `tenantId` on `in_app` dispatch).
- **Q2-C — Notification Endpoints & Guards:**
  - `POST /api/v1/notifications/read-all`: `requireAuth` → `requireStatus("full")`, returns `200 { updatedCount, readAt }`, scopes strictly to `(tenantId, userId, channel: "in_app", readAt: null)`.
  - `GET /api/v1/notifications/unread-count`: `requireAuth` → `requireStatus("read-only")`, returns `200 { unreadCount }`, scopes strictly to `(tenantId, userId, channel: "in_app", readAt: null)`.
- **Q3-A — `GET /api/v1/meetings/:id/recordings/active` Scope:** Owner/Admin + Host/Co-host only (NOT all `MeetingParticipant`s, NOT viewers). Reuses `recordingRepository.findActiveByMeetingId`. Proposed response: `200 { active: boolean, recording: { id, meetingId, startedBy, status, startedAt } | null }`. (Two sub-details pending confirmation in §3.3.)
- **Q3-B — `GET /api/v1/recordings/:id/summary`:** Reuses `checkRecordingAccess`, returns `200 { canDownload, playable, recording: { id, meetingId, meetingTitle, status, startedAt, endedAt, durationSeconds, sizeBytes, ownerName } }`, discloses zero metadata on `403`, logs zero views, issues zero signed URLs, returns `200` with `playable: false` (preserving `canDownload`) for `recording`/`processing`/`failed` states instead of `409`.
- **Q4 — Full-Repository Pagination Fix:** Fix all 9 broken sites (`pagination.ts` + 5 callers + `mailbox.repository.ts` + `invitation.repository.ts`) and add deterministic `id` tie-breakers on `meeting.repository.ts` and `mailbox.repository.ts`.
- **Q5-A — Secret Validation:** Validate `>= 32` actual decoded key-material bytes (distinguishing hex, Base64/Base64url, and UTF-8) for `JWT_SECRET`, `STAFF_JWT_SECRET`, `SUPPORT_JWT_SECRET`, `ENCRYPTION_KEY`, `SEND_TRACKING_KEYS`, `MEDIA_SERVER_WEBHOOK_SECRET`; reject weak/dev placeholders in Production; document `crypto.randomBytes(32)` generation; never log secret values.
- **Q5-B — DKIM Rotation Option A:** Documentation + local `FixtureDnsResolver` test only. Raise new DKIM keys to RSA-3072 via centralized helper; write `docs/security/dkim-rotation.md` (4 steps); no new DB columns or HTTP rotation endpoints; accurately state RSA-3072 is not post-quantum and document email ecosystem limitation.

### 3.2 Additional Design Details (Consistent with Approved Scope)
- **Secret byte-length encoding rules (`src/config/env.ts`):**
  - `ENCRYPTION_KEY`: strictly 64 hex chars (`32` bytes); in `NODE_ENV=production`, also reject trivial/low-entropy keys (all-same-byte, ascending/repeating test patterns like `0123456789abcdef...` from `.env.example`, or `< 16` distinct byte values).
  - `SEND_TRACKING_KEYS`: existing `parseSendTrackingKeyRing` validates 64 hex chars (`32` bytes) per kid, distinct from `ENCRYPTION_KEY`, and rejects dev default in prod; additionally reject trivial single-byte / low-entropy keys in production.
  - `JWT_SECRET`, `STAFF_JWT_SECRET`, `SUPPORT_JWT_SECRET`, `MEDIA_SERVER_WEBHOOK_SECRET`:
    - Pure hex (`/^[0-9a-fA-F]+$/`): decoded byte length = `str.length / 2` → must be `>= 64` hex chars (`>= 32` bytes).
    - Base64 (`base64:` prefix or valid unpadded/padded Base64/Base64url whose decoded byte length is `< 32`, e.g. 16 random bytes encoded as 22–24 Base64 chars): decoded length checked so a 16-byte Base64/Base64url key (`22`–`24` chars) is always rejected (`< 32` bytes). Specifically, for non-hex strings matching Base64/Base64url alphabet (`/^[A-Za-z0-9+/_-]+={0,2}$/`), require decoded byte count `>= 32` (`>= 43` unpadded chars), while general UTF-8 passphrases with non-base64 punctuation require `Buffer.byteLength(val, "utf8") >= 32`!
    - In `NODE_ENV=production`: reject known dev/example placeholders (`media_server_test_webhook_secret`, `super-secret-*`, `kashier_test_*` when `PAYMENT_PROVIDER=kashier`), repeated-character strings, and low-entropy strings (`< 12` distinct characters / single-pattern repeats).
    - Non-production test defaults (`tests/setup/jest-env.ts`, `env.test.ts`, `create-app.test.ts`) updated to valid 64-hex-char (32-byte) high-entropy test fixtures.
- **`recording_views.session_id` FK policy (Q1 Option B):**
  - Keep `session_id CHAR(36) NULL` **without** an FK to `user_sessions` (same pattern as `audit_log` / session references) so session-cleanup retention jobs deleting expired `user_sessions` rows neither fail on `RESTRICT` nor clear `session_id` (`SET NULL`). A deleted session can never authenticate again, and `recording_views` retains accurate historical auditability.
- **Buffer decryption fallback (`src/core/security/crypto.ts`):**
  - `encryptBuffer` prefixes `[0x76, 0x31, 0x3a]` (`"v1:"`) before `[12B IV][16B authTag][ciphertext]`.
  - `decryptBuffer`: if buffer begins with `"v1:"` and has length `>= 3 + 12 + 16`, attempt `v1` AES-256-GCM decryption; if authentication fails, fall back to legacy unversioned `[12B IV][16B authTag][ciphertext]` decryption (eliminating the `1 / 2^24` false-positive risk on legacy random IVs).

### 3.3 Remaining Confirmations Required Before Starting Stage 2

1. **Q3-A Authorization Details (`GET /api/v1/meetings/:id/recordings/active`):**
   - Confirmed: Tenant `owner`/`admin`, meeting `host`, and meeting `co-host` are authorized; viewers and ordinary `MeetingParticipant`s are denied.
   - Please confirm two implementation details where existing meeting routes differ (see §2.2):
     - **(a) `users.meetings_enabled` gate:** Should a non-owner/admin Host or Co-host require `users.meetings_enabled = true` to read active recording status, or skip that flag on this read-only check? *(Recommended: **skip** `users.meetings_enabled` and `recording.enabled` on this read-only status endpoint, matching `GET /meetings/:id` and `GET /recordings/:id`.)*
     - **(b) Unauthorized same-tenant member status code:** Should a same-tenant member who is neither `owner`/`admin` nor Host/Co-host receive **`403 FORBIDDEN`** (matching sibling `/meetings/:id/recordings/estimate` & `/stop`) or **`404 NOT_FOUND`** (matching `GET /meetings/:id` & `GET /recordings/:id`)? *(Recommended: **`403 FORBIDDEN`**; cross-tenant / non-existent meeting IDs always return `404 NOT_FOUND`.)*
2. **Exact Feature Branch Name & Explicit Stage 2 Approval:**
   - Please provide the **exact new feature branch name** to create from fetched `origin/main` (`d2c8a24`), and explicit authorization to create the branch and begin Stage 2 implementation.

---

## 4. Existing Functionality and Components to Reuse

- `src/core/http/pagination.ts` (`buildPaginatedResult`, `parsePagination`).
- `src/core/http/locale.ts` (`localeMiddleware` → `req.ctx.locale`).
- `src/core/http/validate.ts` (Zod `.strict()` validation middleware).
- `src/core/auth/require-auth.ts` (`ctx.actor.sessionId`, `tenantId`, `userId`, `role`), `require-status.ts`, `require-role.ts`.
- `src/modules/platform/notifications/template.renderer.ts` (`renderTemplate`).
- `src/modules/meetings/recordings/recording.repository.ts` (`findActiveByMeetingId`, `findMeetingWithCoHosts`).
- `src/modules/meetings/recording-shares/recording-share.service.ts` (`checkRecordingAccess`, `requireAllowedAccess`, `lookupUserSummaries`).
- `src/core/security/encryption.ts`, `src/core/security/link-token.ts`, `src/core/auth/tokens.ts`, `src/config/send-tracking-keys.ts`.
- `src/integrations/dns/fixture.resolver.ts` (`FixtureDnsResolver`) & `src/modules/domains/dns-checks/record-checker.ts` (`checkRecord`).

---

## 5. Files / Modules to Create or Modify

### 5.1 New Files
| File | Responsibility |
|---|---|
| `prisma/migrations/20261224120000_recording_views_session_dedupe/migration.sql` | Prepared-only additive MySQL 8.0.16+ migration adding `session_id CHAR(36) NULL`, `VIRTUAL` generated column `view_session_key VARCHAR(73)`, and `UNIQUE INDEX recording_views_one_view_per_session_uq (view_session_key)` on `recording_views` (Q1 Option B; NOT executed in Stage 2). |
| `src/core/security/crypto.ts` | Centralized crypto module: versioned `v1:` symmetric encryption (text + buffer with legacy fallback), `isEncryptedValue()`, `needsReencryption()`, pinned `HS256` `signJwt()`/`verifyJwt()`, 256-bit `generateRandomTokenHex()`/`generateRandomTokenBase64Url()`, `sha256Hex()`, and `generateDkimKeyPair()` (RSA-3072). |
| `src/core/security/crypto.test.ts` | Unit tests for `v1:` text/buffer encryption, legacy decryption (including `"v1:"`-prefixed legacy buffer IV fallback), unknown version rejection, pinned `HS256` JWT rejection of `HS384`/`HS512`/`none`/`RS256`, 256-bit tokens, SHA-256, and RSA-3072 DKIM keygen. |
| `src/core/http/pagination.test.ts` | Unit tests for `buildPaginatedResult` proving `limit=1` over `N` rows yields `N` distinct rows with `skip: 1`. |
| `docs/security/crypto-inventory.md` | Full cryptographic inventory table verified against `origin/main` (`d2c8a24`), NIST FIPS 203/204/205 standards mapping, key generation guide, and DKIM/SMTP/TLS limitations. |
| `docs/security/dkim-rotation.md` | 4-step DKIM rotation runbook (generate selector/RSA-3072 key → publish multi-chunk TXT → verify & switch → retire old selector) + localhost DNS fixture verification instructions. |
| `src/modules/domains/domains/dkim-rotation.test.ts` | Localhost DNS fixture test proving full 4-step RSA-3072 DKIM rotation against `FixtureDnsResolver`, `buildExpectedRecords`, and `checkRecord`. |

### 5.2 Modified Files
| File | Changes |
|---|---|
| `prisma/schema/meetings.prisma` | Add `sessionId String? @map("session_id") @db.Char(36)` and `viewSessionKey String? @unique(map: "recording_views_one_view_per_session_uq") @map("view_session_key") @db.VarChar(73)` (with `NEVER write` comment) to `RecordingView`. |
| `prisma/README.md` | Document Section 46: `recording_views.session_id`, `VIRTUAL` `view_session_key`, `recording_views_one_view_per_session_uq` (`20261224120000_recording_views_session_dedupe`, NOT APPLIED). |
| `src/core/http/pagination.ts` | Set `nextCursor` to `items[items.length - 1]?.id ?? null` after popping lookahead row. |
| `src/modules/platform/support/support.repository.ts` | Update inline comment on `listTickets` (line 129) for last-item cursor semantics. |
| `src/modules/meetings/meetings/meeting.repository.ts` | Add `{ id: dir }` tie-breaker to `listForTenant` `orderBy`. |
| `src/modules/mail/mailboxes/mailbox.repository.ts` | Fix manual `nextCursor` pop bug (use last item of current page / `buildPaginatedResult`) + add `{ id: "desc" }` tie-breaker to `orderBy`. |
| `src/modules/identity/invitations/invitation.repository.ts` | Fix manual `nextCursor` pop bug in `listPending` (use last item of current page / `buildPaginatedResult`). |
| `src/modules/platform/notifications/notification.repository.ts` | Add `markAllRead(tenantId, userId, now)` and `countUnread(tenantId, userId)`. |
| `src/modules/platform/notifications/notification.inbox.service.ts` | Render `title`/`body` in request locale (`ctx.locale` with `ar` fallback); derive validated frontend-origin relative `link: string | null` from `templateData` (no template-key route map); add `markAllRead(ctx)` and `getUnreadCount(ctx)`. |
| `src/modules/platform/notifications/notification.controller.ts` & `notification.routes.ts` | Add `GET /notifications/unread-count` (`requireStatus("read-only")`) and `POST /notifications/read-all` (`requireStatus("full")`) before `/notifications/:id/read`. |
| `src/modules/meetings/recordings/recording.service.ts`, `recording.controller.ts`, `recording.routes.ts` | Add `GET /api/v1/meetings/:id/recordings/active` reusing `findMeetingWithCoHosts` + `findActiveByMeetingId`; update `recording.ready` `recording_url` to `${WEB_APP_URL}/meetings/${record.meetingId}/recording?recording=${record.id}` (and include `meeting_id` & `recording_id` in `vars`). |
| `src/modules/meetings/recording-shares/recording-share.schemas.ts` | Add `listRecordingSharesQuerySchema` (`includeRevoked` boolean, default `false`, `.strict()`). |
| `src/modules/meetings/recording-shares/recording-share.repository.ts` | (a) Add `ended_at` & `size_bytes` to `OwnerRecordingContextRow` & `findRecordingContextByIdForAccess`; (b) filter `AND rs.revoked_at IS NULL` by default in `listSharesForOwner`; (c) accept `sessionId: string | null` in `insertRecordingView` (explicit column insert — never touching `view_session_key`) and detect unique conflict on `recording_views_one_view_per_session_uq`. |
| `src/modules/meetings/recording-shares/recording-share.service.ts`, `recording-share.controller.ts`, `recording-share.routes.ts` | (a) Pass `sessionId: ctx.actor.sessionId ?? null` on `/play` view insert and absorb DB unique-constraint conflicts as already-recorded view; (b) add `GET /api/v1/recordings/:id/summary`; (c) forward `includeRevoked` on `GET /:id/shares`; (d) update access-request `recordingUrl` to `${frontendUrl}/meetings/${recording.meetingId}/recording?recording=${recording.id}` AND pass `tenantId: recording.tenantId` on `in_app` notify. |
| `src/config/env.ts` & `.env.example` | Encoding-aware `>= 32` decoded byte validator for all 6 secret env vars + production weak/default rejection + `crypto.randomBytes(32)` generation docs (preserving all existing guards). |
| `src/core/security/encryption.ts` & `src/integrations/payments/card-token.ts` | Delegate `encryption.ts` to `crypto.ts` (`v1:` + legacy decrypt + `isEncryptedValue` + `needsReencryption`); update `card-token.ts` to use `isEncryptedValue()`. |
| `src/core/auth/tokens.ts`, `staff-auth.ts`, `support-token.ts`, `src/modules/meetings/waiting-room/waiting-room.service.ts` | Route all JWT sign/verify calls through pinned `HS256` `signJwt`/`verifyJwt` in `src/core/security/crypto.ts`. |
| `src/modules/send/api-keys/api-key.service.ts` | Raise Send API key random entropy from `randomBytes(16)` to `randomBytes(32)` (256-bit) via `crypto.ts`. |
| `src/modules/domains/domains/domain.service.ts`, `domain-registration.leaf.ts`, `domains.public.ts` | Replace 4 inline RSA-2048 calls with `generateDkimKeyPair()` (RSA-3072) from `src/core/security/crypto.ts`. |
| Test suites & fixtures | Update `tests/setup/jest-env.ts`, `src/config/env.test.ts`, `src/core/http/create-app.test.ts`, `src/core/security/encryption.test.ts`, `src/integrations/payments/card-token.test.ts`, `src/core/auth/*.test.ts`, `src/modules/send/api-keys/api-key.service.test.ts`, `src/modules/platform/notifications/*.test.ts`, `src/modules/platform/support/*.test.ts`, `src/modules/mail/contacts/*.test.ts`, `src/modules/mail/mailboxes/*.test.ts`, `src/modules/identity/invitations/*.test.ts`, `src/modules/meetings/meetings/*.test.ts`, `src/modules/meetings/recordings/*.test.ts`, `src/modules/meetings/recording-shares/*.test.ts`, `src/modules/domains/domains/*.test.ts`. |

---

## 6. Integrations and Dependencies

- **NPM Dependencies:** Zero new packages (Requirement #11). Uses Node.js built-in `node:crypto` + existing `jsonwebtoken` and `argon2`.
- **Circular Dependency Safety (`npm run check:circular` = 0):**
  - `src/core/security/crypto.ts` is a leaf helper importing only `node:crypto`, `jsonwebtoken`, and `src/config/env.ts`.
  - No cross-module internal imports added.
- **Database / Prisma Client (Q1 Option B):**
  - Stage 2 prepares `prisma/schema/meetings.prisma` and `prisma/migrations/20261224120000_recording_views_session_dedupe/migration.sql` **only** (never executes `prisma migrate` or `prisma generate`).
  - Note: Because `recording-share.repository.ts` uses parameterized raw SQL (`$executeRaw` / `$queryRaw`) for `recording_views`, Stage 2 TypeScript compilation and offline mocked Jest tests will pass without running `prisma generate`! Live MySQL verification of the `VIRTUAL` generated column and `UNIQUE INDEX` requires a separately approved **Pre-PR Verification Gate**.
- **DNS Fixture (`FixtureDnsResolver`):** Reused for local RSA-3072 DKIM rotation testing (`dkim-rotation.test.ts`).

---

## 7. Database and Prisma Schema Changes (Q1 Option B)

### 7.1 Prisma Schema (`prisma/schema/meetings.prisma` — `RecordingView`)
Add two nullable fields to `model RecordingView`:
```prisma
  /// Authenticated viewer session ID (`user_sessions.id`) for `/play` dedupe.
  /// NULL for legacy rows and `action = 'download'` rows.
  sessionId      String?             @map("session_id") @db.Char(36)
  /// VIRTUAL generated column: IF(action = 'view' AND session_id IS NOT NULL, CONCAT(recording_id, ':', session_id), NULL).
  /// Enforces at most one `view` row per (recording_id, session_id).
  /// NEVER write to this field from application code — MySQL rejects writes.
  viewSessionKey String?             @unique(map: "recording_views_one_view_per_session_uq") @map("view_session_key") @db.VarChar(73)
```

### 7.2 Migration SQL (`prisma/migrations/20261224120000_recording_views_session_dedupe/migration.sql` — Prepared Only in Stage 2)
```sql
-- NOT APPLIED
-- Deduplicate recording `/play` views to at most one row per (recording_id, session_id).
-- Additive MySQL 8.0.16+ migration (InnoDB, utf8mb4_0900_ai_ci).
-- Uses VIRTUAL (not STORED) because recording_id has ON DELETE CASCADE (MySQL error 3823).
-- Legacy rows keep session_id = NULL and view_session_key = NULL (MySQL UNIQUE allows multiple NULLs).
-- Do NOT run migrate/deploy/push during Stage 2; apply only via an explicitly approved Pre-PR Verification Gate.

ALTER TABLE `recording_views`
    ADD COLUMN `session_id` CHAR(36) NULL AFTER `user_id`,
    ADD COLUMN `view_session_key` VARCHAR(73)
        GENERATED ALWAYS AS (
            IF(`action` = 'view' AND `session_id` IS NOT NULL,
               CONCAT(`recording_id`, ':', `session_id`),
               NULL)
        ) VIRTUAL AFTER `created_at`,
    ADD UNIQUE INDEX `recording_views_one_view_per_session_uq` (`view_session_key`);
```

### 7.3 Compatibility & Pre-PR Verification Gate Requirements
- All existing `recording_views` rows preserve `session_id = NULL` → `view_session_key = NULL` (no backfill or invented session IDs).
- `action = 'download'` rows always evaluate `view_session_key = NULL` (every download is still recorded).
- `prisma/README.md` updated with Section 46.
- **Blocked in Stage 2 (requires separate Pre-PR Verification Gate):** `prisma migrate deploy`, `prisma generate`, and real MySQL 8.0.16+ integration verification of the `VIRTUAL` generated column and concurrent `ER_DUP_ENTRY` handling.

---

## 8. API Endpoints and Validation Changes

### 8.1 New Endpoints

| Method | Full Mounted Path | Auth & Guards | Validation (`.strict()`) | Success Response |
|---|---|---|---|---|
| `GET` | `/api/v1/notifications/unread-count` | `requireAuth`, `requireStatus("read-only")` | None | `200 { unreadCount: number }` |
| `POST` | `/api/v1/notifications/read-all` | `requireAuth`, `requireStatus("full")` | None | `200 { updatedCount: number, readAt: string }` |
| `GET` | `/api/v1/recordings/:id/summary` | `requireAuth`, `requireStatus("read-only")` *(viewer + owner allowlisted via `checkRecordingAccess`)* | `params: recordingIdParamSchema` | `200 { canDownload: boolean, playable: boolean, recording: { id, meetingId, meetingTitle, status, startedAt, endedAt, durationSeconds, sizeBytes, ownerName } }` |
| `GET` | `/api/v1/meetings/:id/recordings/active` | `requireAuth`, `requireStatus("read-only")`, `requireRole("mail.own")` *(Owner/Admin + Host/Co-host in service; pending Q3-A details)* | `params: meetingIdParamSchema` | `200 { active: boolean, recording: { id, meetingId, startedBy, status, startedAt } \| null }` |

### 8.2 Modified Endpoints

| Method | Full Mounted Path | Behavioral Change |
|---|---|---|
| `GET` | `/api/v1/notifications` | Renders `title` and `body` in **request locale** (`ctx.locale` with `ar` fallback); adds `link: string \| null` derived strictly from validated frontend-origin `templateData` URLs; fixes cursor pagination drop-row bug. |
| `GET` | `/api/v1/support/tickets`, `/admin/v1/support/tickets`, `/api/v1/mail/contacts`, `/api/v1/domains`, `/api/v1/meetings`, `/api/v1/mail/mailboxes`, `/api/v1/invitations` | Fixes cursor pagination drop-row bug (`nextCursor` = last returned item + `skip: 1`); adds deterministic `id` tie-breakers to meetings and mailboxes. |
| `GET` | `/api/v1/recordings/:id/play` | Persists `session_id = ctx.actor.sessionId` on `recording_views` and absorbs DB unique-constraint conflicts on `recording_views_one_view_per_session_uq` so repeated/concurrent calls in one session record at most 1 view. |
| `GET` | `/api/v1/recordings/:id/shares` | Adds optional `.strict()` query `?includeRevoked=true\|false` (default `false`); hides revoked shares (`revoked_at IS NOT NULL`) by default. |
| `POST` | `/api/v1/recordings/:id/access-requests` | Side-effect change: owner email & `in_app` `recording_url` links to `${FRONTEND_URL}/meetings/${meetingId}/recording?recording=${recordingId}`, and `in_app` dispatch includes `tenantId`. |

---

## 9. Authentication, Authorization, Security, and Tenant Isolation

- **Notifications:** Every query (`list`, `markRead`, `markAllRead`, `countUnread`) binds `{ tenantId: ctx.actor.tenantId, userId: ctx.actor.userId, channel: "in_app" }`. `link` extraction validates URL origin against configured frontend origin (`WEB_APP_URL` / fallback) before returning a relative `/...` path — rejecting external origins (`https://evil.example/...`), protocol-relative (`//evil.example`), and `javascript:`/`data:` schemes (`null`).
- **Recordings:**
  - `/summary` reuses `checkRecordingAccess` + `requireAllowedAccess` identically to `/play`: unauthorized callers get `403 RECORDING_ACCESS_DENIED` with `{ canRequestAccess: true, hasPendingRequest }` and zero recording metadata; unavailable owning tenant gets `403 RECORDING_UNAVAILABLE`; missing recording gets `404 NOT_FOUND`.
  - `/meetings/:id/recordings/active` binds `meetings.tenant_id = ctx.actor.tenantId` (cross-tenant → `404`), blocks Viewer accounts (`requireRole("mail.own")` → `403`), and restricts access strictly to Tenant Owner/Admin and Meeting Host/Co-host (ordinary participants denied).
  - `/recordings/:id/shares` remains strictly tenant-scoped owner-only (`hostUserId === actor.userId`).
- **Post-Quantum Crypto Hardening:**
  - All 4 JWT-calling files pin `algorithm: "HS256"` / `algorithms: ["HS256"]`.
  - `env.ts` validates `>= 32` decoded key bytes per encoding and rejects weak/default secrets in Production without printing secret values in errors.
  - Encrypted strings & buffers use `v1:` prefix behind `src/core/security/crypto.ts`, keeping legacy ciphertexts readable and updating `card-token.ts`.
  - Send API keys upgraded to 256-bit `crypto.randomBytes(32)` with backward-compatible SHA-256 lookup.

---

## 10. Concurrency Risks, Invariants, Locking (`L1` → `L8`), Constraints, and Retry Strategy

1. **Concurrent `/play` requests in the same viewer session (Q1 Option B):**
   - *Invariant:* At most 1 `recording_views` row with `action = 'view'` per `(recording_id, session_id)`.
   - *Race Condition:* Parallel browser refreshes or multi-tab playback loads calling `GET /play` simultaneously.
   - *DB Concurrency Guard (Authoritative):* Direct `INSERT` into `recording_views` (`session_id = ctx.actor.sessionId`, `action = 'view'`) with MySQL `UNIQUE INDEX recording_views_one_view_per_session_uq (view_session_key)` as the final atomic guard. **No application check-then-insert and no Redis deduplication.**
   - *Conflict Handling:* If MySQL raises `ER_DUP_ENTRY` (`1062` / Prisma `P2002`) specifically on `recording_views_one_view_per_session_uq`, treat as an already-recorded view and return the signed playback URL normally. Any other DB error still propagates and prevents leaking the signed URL.
   - *Retry Safety:* Fully idempotent for the same `sessionId`; different sessions produce distinct `view_session_key` values and are counted independently.
2. **Concurrent `POST /api/v1/notifications/read-all`:**
   - Single atomic `updateMany({ where: { tenantId, userId, channel: "in_app", readAt: null }, data: { readAt: now } })`. Concurrent calls are idempotent and never overwrite an existing `readAt`.
3. **InnoDB Lock Order (`L1` → `L8`):**
   - No new multi-table lock transactions introduced; existing lock orders untouched.

---

## 11. Error Handling, Logging, and Background-Job Behavior

- Standard `AppError` `{ code, message, details }` envelope localized via `errorHandler`.
- Secret hygiene: `env.ts` validation errors identify only the variable name and rule (never print secret values); Pino redaction paths remain intact.
- Background jobs: `recording.ready` (`recording.service.ts`) and `recording.access_requested` (`recording-share.service.ts`) remain post-commit best-effort in isolated `try/catch`; `recording.access_requested` now passes `tenantId: recording.tenantId` on `in_app`.

---

## 12. Automated Testing Strategy

### 12.1 Offline Stage 2 Jest Suites
1. **Pagination (`pagination.test.ts` + 7 affected module test suites):**
   - `limit=1` over `N` rows returning exactly `N` distinct rows without skips or duplicates across `buildPaginatedResult`, notifications, support (customer & staff), contacts, domains, meetings (including tied `startsAt`), mailboxes (including tied `createdAt`), and pending invitations; plus empty pages and final pages.
2. **Notifications (`notification.inbox.test.ts`, `notification.routes.test.ts`):**
   - Request locale rendering (`Accept-Language: ar` vs `en`, including `recording.ready` in both `ar` and `en`).
   - `link` extraction: valid frontend-origin URLs (`recording_url`, `export_url`, `pay_url`), `recording.ready` with `meeting_id` → `/meetings/:meetingId/recording?recording=:id`, legacy `recording.ready` without `meeting_id` → `/recordings/:id`, invalid/external/protocol-relative/`javascript:` URLs → `null`, missing URL → `null`.
   - `POST /api/v1/notifications/read-all`: stamps unread only, preserves already-read `readAt`, repeated call returns `updatedCount: 0`, tenant/user isolation, enforces `requireStatus("full")`.
   - `GET /api/v1/notifications/unread-count`: accurate unread `in_app` count, excludes read/other-user/other-tenant/non-`in_app`, enforces `requireStatus("read-only")`.
3. **Recordings (`recording.service.test.ts`, `recording.routes.test.ts`, `recording-share.service.test.ts`, `recording-share.routes.test.ts`):**
   - `/play`: same `sessionId` repeated & concurrent (`Promise.all`) requests absorb unique-constraint conflict and persist 1 view; distinct `sessionId`s persist separate views; legacy `session_id = NULL` rows coexist safely; `/download` still logs every download; unexpected DB errors still fail closed without returning URL.
   - `/summary`: authorized viewer & owner get full DTO with 0 views inserted and 0 signed URLs issued; `recording`/`processing`/`failed` return `200` with `playable: false` (preserving `canDownload`); `ready`/`stopped_no_space` with live file return `playable: true`; unauthorized returns `403 RECORDING_ACCESS_DENIED` with zero metadata; cross-tenant/unavailable tenant behavior preserved.
   - `/meetings/:id/recordings/active`: Owner/Admin, Host, and Co-host receive `{ active: true, recording }` or `{ active: false, recording: null }`; ordinary `MeetingParticipant` and Viewer accounts denied; cross-tenant returns `404`.
   - `/recordings/:id/shares`: hides revoked by default; `?includeRevoked=true` shows them; unknown query params fail `422`.
   - `/access-requests`: email & `in_app` carry `/meetings/:meetingId/recording?recording=:id` and `in_app` passes `tenantId`.
4. **Permissions Regression:** Re-run `me.permissions.test.ts` and `me.routes.test.ts` untouched.
5. **Post-Quantum Crypto (`crypto.test.ts`, `encryption.test.ts`, `card-token.test.ts`, `env.test.ts`, `create-app.test.ts`, `tokens.test.ts`, `staff-auth.test.ts`, `support-token.test.ts`, `waiting-room.service.test.ts`, `api-key.service.test.ts`, `api-key-auth.test.ts`, `dkim-rotation.test.ts`):**
   - `envSchema`: rejects 16-byte raw, 32-hex-char (16-byte), and 22-char base64url (16-byte) secrets; rejects weak/dev placeholders in Production while keeping non-prod tests valid; never includes secret values in error messages.
   - Encryption: `v1:` prefix on new text/buffer; transparent decryption of legacy unversioned text, legacy buffer, legacy buffer whose IV coincidentally begins with `"v1:"`, and legacy/v1 Kashier card tokens; rejects unknown versions.
   - JWT: rejects `HS384`, `HS512`, `alg: "none"`, `RS256` across all 4 JWT modules.
   - API keys: 256-bit `mr_live_<64 hex>` / `mr_test_<64 hex>` + backward-compatible lookup of legacy 32-hex keys.
   - DKIM rotation: RSA-3072 generation + full 4-step rotation verified locally on `FixtureDnsResolver`.
6. **Mandatory Offline Quality Gates:** `npx prisma validate`, `npm run check:circular` (`0` cycles), `npm run typecheck`, `npm run lint`, `npm run build`, and Postman JSON parse validation.

### 12.2 Deferred to Separately Approved Pre-PR Verification Gate (Q1 Option B)
- `prisma migrate deploy` (applying `20261224120000_recording_views_session_dedupe`)
- `prisma generate`
- Real MySQL 8.0.16+ integration verification of `recording_views.view_session_key` (`VIRTUAL` generated column + `UNIQUE INDEX` concurrent `/play` race + legacy `NULL` row coexistence)

---

## 13. Documentation Deliverables (Stage 2)

1. `docs/security/crypto-inventory.md`
2. `docs/security/dkim-rotation.md`
3. `.env.example` (secret generation commands + 32-byte examples)
4. `prisma/README.md` (Section 46 — `recording_views` session dedupe migration)
5. `docs/postman/Mail-Real all team.postman.json` (minimal updates for the 4 new endpoints + `includeRevoked` query, JSON-validated)
6. `AGENT/project-context/` updates (`AUTHENTICATION_AND_SECURITY.md`, `API_ARCHITECTURE.md`, `NOTIFICATIONS.md`, `KNOWN_LIMITATIONS_AND_RISKS.md`)
7. `AGENT/features/api-fixes-and-post-quantum-crypto/IMPLEMENTATION_REPORT.md` (including all 4 mandatory history sections + full pagination audit)
8. `AGENT/PR/api-fixes-and-post-quantum-crypto.md` (exact 10-section template)
9. `AGENT/features/api-fixes-and-post-quantum-crypto/HANDOFF.md`

---

## 14. Implementation Order and Dependencies

1. **Pre-Implementation Git Workflow (only after user provides exact branch name & explicit Stage 2 approval):** Re-verify clean working tree & stashes, verify target branch does not exist locally or remotely, `git fetch origin main`, `git checkout -b <exact-user-branch-name> origin/main`.
2. **Core Crypto & Env Foundation:** `env.ts` + `.env.example` + test fixtures → `src/core/security/crypto.ts` + `encryption.ts` + `card-token.ts` → JWT pinning in all 4 JWT files → `api-key.service.ts` 256-bit keys → DKIM RSA-3072 consolidation + `docs/security/dkim-rotation.md` + `dkim-rotation.test.ts` → `docs/security/crypto-inventory.md`.
3. **Full-Repository Pagination Fix:** `pagination.ts` + `support.repository.ts` + `meeting.repository.ts` + `mailbox.repository.ts` + `invitation.repository.ts` + tests across all affected sites.
4. **Notifications Fixes & New Endpoints:** `notification.repository.ts` → `notification.inbox.service.ts` → `notification.controller.ts` → `notification.routes.ts` + tests.
5. **Recordings & Recording Shares (Q1 Option B + Q3-A + Q3-B):**
   - Prepare `prisma/schema/meetings.prisma`, `prisma/migrations/20261224120000_recording_views_session_dedupe/migration.sql`, and `prisma/README.md` §46 (prepared only — never executed in Stage 2).
   - Implement `GET /meetings/:id/recordings/active` + `recording.ready` URL update in `recording.*`.
   - Implement DB-backed `/play` session dedupe, `GET /recordings/:id/summary`, default-hidden revoked shares (`?includeRevoked`), and access-request URL + `tenantId` fix in `recording-share.*` + tests.
6. **Stage 2 Verification, Postman & Documentation:** Run offline quality gates + Jest suites, update Postman (validate JSON), update project-context docs, write `IMPLEMENTATION_REPORT.md`, `AGENT/PR/api-fixes-and-post-quantum-crypto.md`, and `HANDOFF.md`, then stop before any DB operation, commit, or push.

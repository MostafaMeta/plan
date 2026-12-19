# Implementation Plan — Workspace API Fixes, Notifications, Recordings & Post-Quantum Cryptography Hardening

**Feature Folder:** `AGENT/features/api-fixes-and-post-quantum-crypto/`  
**Stage:** Stage 1 — Review & Implementation Planning (Awaiting Explicit Approval)  
**Target Base Branch:** `origin/main` (inspected at `874c297`; note local checkout is currently `feat/personal-meeting-rules` at `15d92d7` — see §2.1 & §3.3 Q6)  
**References:**
- BRD v1.8 §10 (Meetings & Cloud Recordings), §14.3 (Notifications), §16–§17 (Auth & Security), §25 (Account Status Matrix), §26 (Permissions Matrix), §27 (Entitlements)
- Workspace Test PDF Sections 11–15 («عيوب ونواقص»)
- NIST FIPS 203 (ML-KEM), FIPS 204 (ML-DSA), FIPS 205 (SLH-DSA), August 2024
- Schema Lessons & `prisma/README.md` (especially `recordings`, `recording_shares`, `recording_views`, `domains`, `notifications`, `share_links`, `send_api_keys`)
- Prior reports & context: `AGENT/project-context/*`, `docs/reports/notifications-rendered-content.md`, PR #107 (`b99a807`)

---

## 1. Scope, Requirements, and Acceptance Criteria

### 1.1 Requirements Mapping

| # | Area | Requirement | Current State on `origin/main` | Planned Action |
|---|---|---|---|---|
| 1 | Pagination | `nextCursor` + `skip: 1` drops 1 row per page (notifications, support tickets, contacts). Use one rule everywhere: drop `skip: 1`, or make `nextCursor` the last item of the current page. | `buildPaginatedResult` pops the lookahead `(limit+1)` row and sets `nextCursor = popped.id`, while **all 5 callers** (`notification.repository.ts`, `support.repository.ts` customer & staff, `contact.service.ts`, `domain.repository.ts`, `meeting.repository.ts`) pass `{ cursor: { id }, skip: 1 }`, dropping 1 row per page boundary. `mailbox.repository.ts` duplicates the exact same bug. Meanwhile `alias.repository.ts`, `group.repository.ts`, `reserved-name.repository.ts`, and `sales-lead.service.ts` already use `last item of current page + skip: 1`. | Unify on **`nextCursor` = last item of current page + `skip: 1`** in `src/core/http/pagination.ts` (`buildPaginatedResult`) and align `mailbox.repository.ts` (see Q4). |
| 2 | Notifications | Items return `title`, `body` (**request locale**), and `link`; add `POST /api/v1/notifications/read-all` and `GET /api/v1/notifications/unread-count`. | `GET /api/v1/notifications` returns `title` and `body` rendered from `item.locale` (row locale, not `ctx.locale` request locale), omits `link`, and lacks `read-all` and `unread-count`. Also `recording-share.service.ts:2037` omits `tenantId` on `recording.access_requested` `in_app` notify (silently skipped). | Switch rendering to `ctx.locale` (request locale with `ar` fallback), add `link` resolution, add `POST /api/v1/notifications/read-all` and `GET /api/v1/notifications/unread-count`, and fix missing `tenantId` on `recording.access_requested` `in_app` dispatch. |
| 3 | Recordings | (a) `/play` logs one view per viewer session, not every call; (b) `GET /api/v1/recordings/:id/summary` without logging a view; (c) `GET /api/v1/meetings/:id/recordings/active`; (d) `GET /api/v1/recordings/:id/shares` hides revoked shares by default; (e) access-request email links to `/meetings/:meetingId/recording?recording=:id`. | (a) `/play` inserts a `recording_views` row on every call; (b) `/summary` does not exist; (c) `/meetings/:id/recordings/active` does not exist (though `recordingRepository.findActiveByMeetingId` exists); (d) `listSharesForOwner` returns revoked shares by default; (e) `dispatchAccessRequestedOwnerNotifications` builds `/recordings/:id`. | Implement all 5 items (pending Q1 & Q3 confirmation on dedupe storage and DTO/guard details). |
| 4 | `GET /api/v1/me` Permissions | Add effective `permissions` (`PermissionAction[]`) filtered by role, plan entitlements, `users.meetings_enabled`, and active products. | **✅ DONE on `origin/main` (PR #107, `b99a807`)** — verified in `src/modules/identity/me/me.permissions.ts` (`permissions` + `lockedPermissions` with reason `"role" \| "plan" \| "user" \| "product"`). | No code change; re-verify existing test suites (`me.permissions.test.ts`, `me.routes.test.ts`) on the new feature branch. |
| 5 | Post-Quantum Inventory | `docs/security/crypto-inventory.md`: one row per cryptographic use (`file`, `purpose`, `algorithm`, `key size`, `key source`, `quantum-safe yes/no`, `action`) covering JWT, AES at rest, Kashier card token, tracking tokens, share links, API keys, password/OTP hashing, TOTP, webhook signatures, DKIM, TLS, and every search hit. | Does not exist on `origin/main` (`docs/security/` currently contains only `route-list.md`). | Create complete `docs/security/crypto-inventory.md` verified against full-repo search of `createCipheriv`, `createDecipheriv`, `createHmac`, `createHash`, `randomBytes`, `jwt.sign`, `jwt.verify`, `generateKeyPair`, `argon2`, `hkdf`, `randomInt`, and TLS configs. |
| 6 | Post-Quantum Key Enforcement | `env.ts` refuses to start unless `JWT_SECRET`, `ENCRYPTION_KEY`, and every other HMAC/AES key is `>= 32` random bytes; document how to generate them. | `ENCRYPTION_KEY` (64 hex = 32B) and `SEND_TRACKING_KEYS` (64 hex = 32B) are enforced. `JWT_SECRET`, `STAFF_JWT_SECRET`, `SUPPORT_JWT_SECRET` only enforce `.min(32)` chars (allowing 32 hex chars = 16B!). `MEDIA_SERVER_WEBHOOK_SECRET` enforces `.min(16)` with dev default allowed in prod. | Enforce `>= 32` decoded bytes (reject `< 32` UTF-8 bytes AND pure-hex `< 64` chars) on all JWT/HMAC/AES keys; reject dev defaults/weak keys in production; document key generation in `.env.example` and `docs/security/crypto-inventory.md`. |
| 7 | Post-Quantum JWT Pinning | Pin JWT algorithm explicitly on sign and verify (`HS256` or `HS512`, never `none` or asymmetric); no RS/ES keys. | **0 of 7** JWT-calling files pin `algorithm`/`algorithms` (`tokens.ts`, `staff-auth.ts`, `support-token.ts`, `auth.service.ts`, `otp.service.ts`, `personal.service.ts`, `waiting-room.service.ts`). | Centralize JWT sign/verify in one core crypto module pinning `HS256` on both `sign` and `verify`; migrate all 7 files to use it (zero direct `jsonwebtoken` calls bypassing algorithm pinning). |
| 8 | Post-Quantum Versioned Encryption | Every encrypted value at rest carries a version prefix (e.g. `v1:`) behind one module so algorithms/keys can be swapped later without a bulk migration; old values still decrypt. | `encryption.ts` outputs unversioned `iv:authTag:ciphertext` (text) and `[12B iv][16B tag][ct]` (buffer). `card-token.ts` regex `isEncryptedCardToken` only matches unversioned 3-part hex! | Add `v1:` version registry in `src/core/security/encryption.ts` (text `v1:<iv>:<tag>:<ct>` and buffer `v1:` prefix) with transparent legacy decryption, `isEncryptedValue()` helper, and `needsReencryption()` helper; update `card-token.ts` to use `isEncryptedValue()`. |
| 9 | Post-Quantum Random Tokens & Lookup Hashes | Random tokens (share links, reset, invite, API keys) are `>= 256` bits from `crypto.randomBytes`; lookup hashes use SHA-256 or stronger. | Share links (`32B`), reset tokens (`32B` + SHA-256), invite tokens (`32B` + SHA-256), meeting join tokens (`32B`), webhook secrets (`32B`) are compliant. **GAP:** `src/modules/send/api-keys/api-key.service.ts:81` uses `crypto.randomBytes(16)` (**128 bits**)! | Raise Send API key generation in `api-key.service.ts` to `crypto.randomBytes(32).toString("hex")` (256 bits) via a shared `randomToken` helper in `src/core/security/`; verify backward compatibility with existing SHA-256 lookup (`api-key-auth.ts`). |
| 10 | Post-Quantum DKIM & Rotation | Keep RSA (raise new keys to 3072 bits if receivers accept it in testing); add documented rotation procedure (new selector, publish, switch, retire); document in inventory that DKIM & inter-MTA SMTP cannot be post-quantum until the email ecosystem supports it. | 3 files (4 sites: `domain.service.ts` ×2, `domain-registration.leaf.ts`, `domains.public.ts`) generate RSA 2048 inline. `record-checker.ts` already joins multi-chunk TXT strings and handles `<= 1000` chars (3072-bit TXT is ~584 chars). `fixtures/dns.json` + `FixtureDnsResolver` exist. | Centralize DKIM keypair generation (`RSA 3072`) in one helper; write `docs/security/dkim-rotation.md` (new selector → publish → verify & switch → retire); document ecosystem limitation in `crypto-inventory.md`; verify the full rotation steps on localhost with `FixtureDnsResolver` and Jest tests. |
| 11 | No New Dependencies | No new npm dependencies without approval; Node built-in `node:crypto` only. | Existing deps: `node:crypto`, `jsonwebtoken`, `argon2`. | Zero `package.json` dependency additions. |
| 12 | Permission Names | Use exact `PermissionAction` names; no new names. | **✅ DONE on `origin/main` (PR #107, `b99a807`)**. | Preserve untouched. |

### 1.2 Acceptance Criteria Verification Plan

1. **`limit=1` over N rows returns exactly N distinct rows** — Jest pagination tests across `buildPaginatedResult`, notifications, support tickets (customer & staff), contacts, domains, meetings, and mailboxes proving `N` pages yield all `N` distinct rows with zero drops/duplicates.
2. **`recording.ready` shows readable text in `ar` and `en`** — Jest tests on `GET /api/v1/notifications` with `Accept-Language: ar` and `Accept-Language: en` against seeded `recording.ready` `in_app` templates verifying readable Arabic and English `title`, `body`, and `link`.
3. **Refreshing the player does not raise the view count** — Jest service & route tests calling `GET /api/v1/recordings/:id/play` repeatedly (and concurrently) within the same viewer session (`sessionId`), verifying `recording_views` increments once, while a second distinct `sessionId` logs a second view; plus `GET /api/v1/recordings/:id/summary` logs zero views.
4. **✅ DONE on `origin/main` (PR #107):** Member with meetings off on Trial gets `["mail.own"]`; owner gets every plan-allowed action.
5. **✅ DONE on `origin/main` (PR #107):** Every action in `permissions` is accepted by `requireRole` + entitlement checks; excluded actions are refused.
6. **`docs/security/crypto-inventory.md` lists every use** found by searching `createCipheriv`, `createHmac`, `createHash`, `randomBytes`, `jwt.sign`, `generateKeyPair`, and `argon2` across `src/`.
7. **App refuses to start with a 16-byte `JWT_SECRET` or `ENCRYPTION_KEY`** (both 16-byte raw strings and 32-hex-char 16-byte strings) — verified in `src/config/env.test.ts`.
8. **Pre-change encrypted value still decrypts after change** — unit tests feeding legacy unversioned `iv:tag:ct` strings, legacy unversioned buffers, and legacy Kashier card tokens into `decrypt`, `decryptBuffer`, and `decryptCardTokenForCharge`.
9. **`jwt.verify` rejects a token signed with another algorithm** — unit tests verifying tokens signed with `HS512`, `HS384`, `alg: "none"`, and `RS256` are rejected across customer, staff, support, session, and guest token verifiers.
10. **DKIM rotation steps written and tried once on localhost with the DNS fixture** — `docs/security/dkim-rotation.md` documented + localhost verification against `FixtureDnsResolver` (and automated Jest test) exercising 3072-bit RSA keygen, multi-chunk TXT publish, dual-selector overlap, switch, and retirement.
11. **Tests for every change** — colocated Jest unit & route suites covering happy paths, edge cases, backward compatibility, RBAC, tenant isolation, and concurrency.

---

## 2. Review Findings and Relevant BRD / Schema Lesson References

### 2.1 Repository & Git Continuity State (Verified)
- **Active local branch:** `feat/personal-meeting-rules` at commit `15d92d7`.
- **Target `origin/main` HEAD:** `874c297` (ahead of `feat/personal-meeting-rules`; includes PR #95, PR #96 security hardening, and PR #107 `b99a807` adding `src/modules/identity/me/me.permissions.ts`).
- **Uncommitted working-tree change:** `docs/postman/Mail-Real all team.postman.json` has local unstaged modifications (`+154 / -4713` lines). Per `AGENTS.md` / `TASK_INSTRUCTIONS.md`, this file was NOT touched and must be preserved / explicitly resolved by the user before creating the Stage 2 feature branch from `origin/main`.
- **Existing stashes:** 11 pre-existing stashes (`stash@{0}`..`stash@{10}`) from unrelated prior branches; untouched.

### 2.2 Codebase Inspection Findings (Verified Against `origin/main`)
1. **Pagination Drop-Row Bug (Broader than 3 modules):**
   - `src/core/http/pagination.ts:39-52` pops the `(limit + 1)`th row and returns its ID as `nextCursor`.
   - Every caller of `buildPaginatedResult` — `notification.repository.ts:38`, `support.repository.ts:141,282`, `contact.service.ts:92`, `domain.repository.ts:187`, and `meeting.repository.ts:141` — uses Prisma `cursor: { id }, skip: 1`, dropping 1 row on every page transition.
   - `src/modules/mail/mailboxes/mailbox.repository.ts:434-445` manually repeats the exact same bug (previously flagged in `AGENT/project-context/KNOWN_LIMITATIONS_AND_RISKS.md:16`).
   - `meeting.repository.ts:135` (`orderBy: { startsAt }`) and `mailbox.repository.ts:438` (`orderBy: { createdAt: "desc" }`) lack a secondary `{ id }` tie-breaker in `orderBy`, which can cause unstable pagination on identical timestamps.
   - Conversely, `alias.repository.ts`, `group.repository.ts`, `reserved-name.repository.ts`, and `sales-lead.service.ts` already use `nextCursor = last returned item + skip: 1`.
2. **Notifications Locale, Link & Hidden Bug:**
   - `src/modules/platform/notifications/notification.inbox.service.ts:52` renders templates using `item.locale` (stored at creation time) instead of `ctx.locale` (resolved from `?locale=`, `x-locale`, `Accept-Language` via `src/core/http/locale.ts`).
   - `prisma/seed/platform.seed.ts:1537-1546` already seeds `recording.ready` (`channel: "in_app"`) in both `ar` and `en` with placeholders `{{meeting_title}}`, `{{meeting_date}}`, `{{duration}}`, `{{size}}`, matching `recording.service.ts:1368-1374`.
   - **Hidden bug found:** `src/modules/meetings/recording-shares/recording-share.service.ts:2037-2047` omits `tenantId` when dispatching the `recording.access_requested` `in_app` notification. Because `src/modules/platform/notifications/notification.service.ts:143` skips any `in_app` call missing `input.tenantId`, owners currently NEVER receive the `in_app` notification for access requests.
   - `GET /api/v1/notifications` and `POST /api/v1/notifications/:id/read` currently use `requireAuth` + `requireStatus("full")`.
3. **Recordings & Recording Shares:**
   - `recording-share.service.ts:1144` unconditionally inserts a `recording_views` row on every `GET /api/v1/recordings/:id/play` call. `ctx.actor.sessionId` (`user_sessions.id`) is already attached by `requireAuth` (`src/core/auth/require-auth.ts:136`).
   - `recording-share.repository.ts:361-405` (`listSharesForOwner`) returns revoked shares (`revoked_at IS NOT NULL`) by default (only sorted after active shares).
   - `recording-share.service.ts:2027` sets the access-request `recordingUrl` to `${frontendUrl}/recordings/${recording.id}` instead of `${frontendUrl}/meetings/${recording.meetingId}/recording?recording=${recording.id}`. Note `OwnerRecordingContextRow` already selects `meeting_id`.
   - `recording.repository.ts` already implements `findActiveByMeetingId(tx, meetingId)` (`WHERE meeting_id = ? AND status = 'recording' LIMIT 1`), and `recordings` enforces at most one active recording per meeting via the `VIRTUAL` generated column `active_meeting_id` UNIQUE index (`prisma/schema/meetings.prisma:285`).
4. **Complete Cryptographic Audit Findings (`origin/main`):**
   - **JWTs (7 files):** `src/core/auth/tokens.ts` (7 pairs), `src/core/auth/staff-auth.ts`, `src/core/auth/support-token.ts`, `src/modules/identity/auth/auth.service.ts` (5 signs + 1 verify), `src/modules/identity/otp/otp.service.ts` (1 sign), `src/modules/identity/personal/personal.service.ts` (2 signs), `src/modules/meetings/waiting-room/waiting-room.service.ts` (1 sign + 1 verify). **None** currently pin `algorithm` or `algorithms`.
   - **Encryption at rest (`src/core/security/encryption.ts`):** Used by 11 production files across 6 MySQL `@db.Text` columns (`subscriptions.kashier_card_token`, `domains.dkim_private_key_enc`, `users.twofa_secret_enc`, `staff_users.twofa_secret_enc`, `mail_migrations.login_enc`, `send_webhooks.secret_enc`) plus binary `ObjectStorage` objects (`email-payload.store.ts`). All 6 DB columns are `@db.Text` (64 KiB), easily accommodating the `v1:` prefix (+3 bytes).
   - **Critical compatibility catch (`src/integrations/payments/card-token.ts:15-20`):** `isEncryptedCardToken()` checks `^[0-9a-f]{24}:[0-9a-f]{32}:[0-9a-f]*$`. Without updating it to accept `v1:` versioned ciphertexts, newly encrypted Kashier card tokens would fail detection and be returned raw instead of decrypted!
   - **Random tokens < 256 bits:** `src/modules/send/api-keys/api-key.service.ts:81` uses `crypto.randomBytes(16).toString("hex")` (128 bits). `api-key-auth.ts` only validates prefix `mr_live_`/`mr_test_` and hashes via SHA-256 (`@db.Char(64)`), so raising new keys to `crypto.randomBytes(32)` (256 bits) is 100% backward compatible with existing keys.
   - **Other random tokens:** `share-link.service.ts` (32B), `link-token.ts` (32B + SHA-256), `resetToken.ts` (32B), `meeting.service.ts` joinToken (32B), `webhook.ssrf.ts` signing secret (32B) are already `>= 256` bits. (`totp.ts` uses 20B / 160-bit per RFC 6238 SHA-1 default; `staff.service.ts` uses 16B for one-time forced-change temp password; `domain*.ts` uses 16B for public DNS TXT `ownershipToken`.)
   - **Env secrets (`src/config/env.ts`):** `JWT_SECRET`, `STAFF_JWT_SECRET`, `SUPPORT_JWT_SECRET` allow 32-char hex strings (16 bytes of entropy!). `MEDIA_SERVER_WEBHOOK_SECRET` allows `.min(16)` and defaults to `"media_server_test_webhook_secret"` even in production. `KASHIER_API_KEY` / `KASHIER_SECRET_KEY` accept placeholder defaults if `PAYMENT_PROVIDER=kashier`. Test fixtures (`tests/setup/jest-env.ts`, `src/config/env.test.ts`, `src/core/http/create-app.test.ts`) currently use 32-digit numeric strings (`"1234567890..."`) and `"0".repeat(64)`.
   - **DKIM RSA keys:** Generated inline in 3 production files (4 sites) at 2048 bits (`domain.service.ts` ×2, `domain-registration.leaf.ts`, `domains.public.ts`). `domains.dkim_public_key` (`@db.Text`), `domain_dns_records.expected_value`/`found_value` (`@db.Text`), and `record-checker.ts` (joins multi-chunk TXT arrays, 1000-char limit vs ~584 chars for RSA-3072) all support RSA 3072 without schema changes.
   - **Tracking tokens (`src/modules/send/events/tracking.ts`):** Already versioned (`0x01 || kid || salt16 || iv12 || ct || tag16`), AES-256-GCM with HKDF-SHA256 per-token keys and 32-byte key ring `SEND_TRACKING_KEYS`.
   - **TLS:** Outbound IMAPS (`imapflow.imap-client.ts`, `minVersion: "TLSv1.2"`) and outbound customer webhooks (`webhook.ssrf.ts`, `rejectUnauthorized: true`, IP-pinned SNI). Inbound HTTPS and SMTP/S3/MySQL/Redis TLS are infrastructure/runtime-managed; classical ECDHE/RSA handshakes are documented as non-quantum-safe (hybrid X25519MLKEM768 per FIPS 203 is an infra/OpenSSL 3.5+ upgrade).

---

## 3. Confirmed Requirements, Proposed Decisions, and Unresolved Questions

### 3.1 Confirmed Requirements (Directly from Task Spec & BRD)
- Fix cursor pagination row-drop bug across notifications, support tickets, and contacts with one consistent rule everywhere (`limit=1` over `N` rows returns `N` distinct rows).
- Notifications return `title`, `body` (in **request locale**), and `link`; add `POST /api/v1/notifications/read-all` and `GET /api/v1/notifications/unread-count`; `recording.ready` renders readable `ar` and `en` text.
- Recordings: `/play` logs one view per viewer session; add `GET /api/v1/recordings/:id/summary` (no view logged); add `GET /api/v1/meetings/:id/recordings/active`; `GET /api/v1/recordings/:id/shares` hides revoked shares by default; access-request email links to `/meetings/:meetingId/recording?recording=:id`.
- `GET /api/v1/me` permissions (Req #4 & #12) are confirmed complete on `origin/main` (PR #107, `b99a807`).
- Post-quantum: create complete `docs/security/crypto-inventory.md`; enforce `>= 32` random bytes on all HMAC/AES keys in `env.ts` + document generation; pin JWT algorithm on sign/verify (`HS256`) everywhere with zero RS/ES/`none`; prefix encrypted values at rest with `v1:` behind one crypto module while still decrypting pre-change values; ensure random tokens `>= 256` bits (`crypto.randomBytes`) and lookup hashes `>= SHA-256`; keep DKIM RSA (raise new keys to 3072 bits), write rotation procedure, test once on localhost with DNS fixture, and note DKIM/SMTP ecosystem constraint; zero new npm dependencies.

### 3.2 Proposed Implementation Decisions (Low-Risk Defaults)
- **JWT algorithm choice:** Pin `HS256` (over `HS512`) so existing in-flight HS256 cookies remain valid on deploy while satisfying Req #7 ("HS256 or HS512, never none or asymmetric") and providing 128-bit post-quantum security with 256-bit keys.
- **Central crypto façade:** Keep existing imports working (`src/core/security/encryption.ts`, `src/core/auth/tokens.ts`) while putting shared primitives (`encrypt`, `decrypt`, `encryptBuffer`, `decryptBuffer`, `isEncryptedValue`, `needsReencryption`, `signJwt`, `verifyJwt`, `generateRandomToken`, `sha256Hex`, `generateDkimKeyPair`) behind a centralized, version-tagged `src/core/security/crypto.ts` module (with `encryption.ts` delegating to or re-exporting from it) to prevent circular dependencies (`0` cycles).
- **Bug fix on `recording.access_requested` `in_app`:** Pass `tenantId: recording.tenantId` in `dispatchAccessRequestedOwnerNotifications` so owners receive the in-app access-request notification instead of it being silently dropped by `notification.service.ts:143`.
- **Shares list opt-in:** Support `?includeRevoked=true` (default `false`) on `GET /api/v1/recordings/:id/shares` with `.strict()` query validation so revoked shares are hidden by default while remaining inspectable on demand.

### 3.3 Unresolved Questions Requiring User Confirmation

1. **Q1 — `/play` view-per-session deduplication storage (Req #3, AC #3):**
   - **What is unclear:** Whether per-session view deduplication should be tracked in Redis (zero DB migration) or persisted in MySQL `recording_views` (requires schema + migration).
   - **Why it matters:** Affects durability across Redis restarts vs whether a DB migration / Pre-PR Verification Gate is required.
   - **Options:**
     - **Option A (Recommended):** Atomic Redis `SET recording:view-dedupe:<recordingId>:<sessionId> 1 EX <ttl> NX` (TTL = 30 days / `REFRESH_TOKEN_TTL_DAYS`, with in-memory fallback in test mode and fail-open on Redis outage so playback is never blocked). Zero schema changes.
     - **Option B:** Add nullable `session_id CHAR(36)` + `VIRTUAL` generated column `view_session_key` UNIQUE index on `recording_views` and use `INSERT IGNORE` / duplicate catch (100% DB-durable, requires new Prisma migration + Pre-PR Gate).
2. **Q2 — Notification `link` mapping, `read-all` / `unread-count` response shapes & status guard (Req #2):**
   - **What is unclear:** (a) Exact `link` format (relative frontend path vs full URL) and mapping for templates whose `templateData` does not store a URL; (b) whether `recording.ready`'s `link` should be `/meetings/:meetingId/recording?recording=:id` or `/recordings/:id`; (c) exact JSON keys for `read-all` and `unread-count`; (d) whether `GET /notifications/unread-count` uses `requireStatus("read-only")` or `requireStatus("full")`.
   - **Options / Recommendation:**
     - `link: string | null` as a **relative frontend path**: normalize URLs in `templateData` (`recording_url`, `export_url`, `pay_url` — strip configured frontend origin to relative `/...`), fall back to a deterministic `templateKey` route map (`domain.*` → `/domains`, `meeting.credit_*` → `/meetings`, `storage.usage_alert` → `/drive`, `mail.*` → `/mail`, `send.*` → `/send`, else `null`). For `recording.ready`, pass `meeting_id` in `vars` for new rows and derive `/meetings/${meetingId}/recording?recording=${recordingId}` when present (falling back to `/recordings/${id}` for older rows).
     - `POST /api/v1/notifications/read-all` → `200 { updatedCount: number, readAt: string }` (`requireStatus("full")`).
     - `GET /api/v1/notifications/unread-count` → `200 { unreadCount: number }` (`requireStatus("read-only")` so restricted users can still see badge counts, or confirm `full` if you prefer parity with `GET /notifications`).
3. **Q3 — `GET /api/v1/meetings/:id/recordings/active` & `GET /api/v1/recordings/:id/summary` contracts (Req #3):**
   - **What is unclear:** (a) Who may call `GET /api/v1/meetings/:id/recordings/active` (host/co-host only vs host/co-host + tenant `owner`/`admin` + meeting participants) and what it returns when no recording is active (`200 { active: false, recording: null }` vs `404`); (b) exact DTO fields for `GET /api/v1/recordings/:id/summary` and whether it should succeed (`200`) for non-ready recordings (`recording`/`processing`/`failed`) with `playable: false`.
   - **Recommendation:**
     - `GET /api/v1/meetings/:id/recordings/active`: `requireAuth` → `requireStatus("read-only")` → `requireRole("mail.own")`, allowing host, co-host, and tenant `owner`/`admin` (cross-tenant → `404`; unauthorized same-tenant member → `403`), returning `200 { active: boolean, recording: { id, meetingId, startedBy, status, startedAt } | null }`.
     - `GET /api/v1/recordings/:id/summary`: `requireAuth` → `requireStatus("read-only")` (viewer & owner allowlisted via `checkRecordingAccess`, zero metadata on `403`), returning `200 { canDownload, playable, recording: { id, meetingId, meetingTitle, status, startedAt, endedAt, durationSeconds, sizeBytes, ownerName } }` without throwing `409` on processing recordings and without logging a view.
4. **Q4 — Scope of pagination fix beyond notifications, support tickets, and contacts (Req #1):**
   - **What is unclear:** Fixing `buildPaginatedResult` automatically fixes notifications, support tickets, contacts, domains, and meetings. `src/modules/mail/mailboxes/mailbox.repository.ts` has the exact same manual bug (`KNOWN_LIMITATIONS_AND_RISKS.md:16`).
   - **Recommendation:** Fix `mailbox.repository.ts` too (plus add deterministic `id` tie-breaker on `meeting.repository.ts` and `mailbox.repository.ts`) so **100%** of `skip: 1` cursor queries follow one unified rule.
5. **Q5 — `env.ts` secret byte-length enforcement & DKIM rotation scope (Req #6, #10):**
   - **`env.ts`:** Recommend rejecting both `< 32` UTF-8 bytes AND pure-hex strings `< 64` hex chars (`< 32` decoded bytes) on `JWT_SECRET`, `STAFF_JWT_SECRET`, `SUPPORT_JWT_SECRET`, and `MEDIA_SERVER_WEBHOOK_SECRET`, rejecting dev defaults/single-repeated-char keys in `NODE_ENV=production`, and updating test env fixtures (`tests/setup/jest-env.ts`, `env.test.ts`, `create-app.test.ts`) to 64-hex-char keys. Confirm this matches your expectation.
   - **DKIM rotation:** Recommend documenting the 4-step procedure in `docs/security/dkim-rotation.md`, raising new DKIM keys to RSA 3072 via one shared helper, and proving the steps on localhost with `FixtureDnsResolver` + Jest tests (no new DB columns or HTTP rotation endpoints). Confirm if you want documentation + fixture verification only (Option A) vs adding DB/HTTP rotation endpoints (Option B).
6. **Q6 — Pre-implementation Git workflow (branch name & uncommitted Postman diff):**
   - Local checkout is `feat/personal-meeting-rules` (`15d92d7`) with unstaged changes in `docs/postman/Mail-Real all team.postman.json` (`+154 / -4713` lines).
   - Please provide: (a) the exact new feature branch name to create from fetched `origin/main` upon Stage 1 approval, and (b) how you want the unstaged `docs/postman/Mail-Real all team.postman.json` diff handled before switching branches.

---

## 4. Existing Functionality and Components to Reuse

- `src/core/http/pagination.ts` (`buildPaginatedResult`, `parsePagination`) — single shared pagination helper.
- `src/core/http/locale.ts` (`localeMiddleware` → `req.locale` → `req.ctx.locale`) — request locale already wired on every authenticated request.
- `src/core/http/validate.ts` — standard Zod `.strict()` route validation middleware.
- `src/core/auth/require-auth.ts`, `require-status.ts`, `require-role.ts` — existing auth, status, and RBAC middleware (`ctx.actor.sessionId`, `ctx.actor.tenantId`, `ctx.actor.userId`, `ctx.actor.role`).
- `src/modules/platform/notifications/template.renderer.ts` (`renderTemplate`) — existing placeholder renderer (`escapeHtml: false` for `in_app`).
- `src/modules/meetings/recordings/recording.repository.ts` (`findActiveByMeetingId`, `findMeetingWithCoHosts`) — active recording lookup already implemented.
- `src/modules/meetings/recording-shares/recording-share.service.ts` (`checkRecordingAccess`, `requireAllowedAccess`, `lookupUserSummaries`) — existing cross-tenant viewer/owner access gate.
- `src/core/queue/connection.ts` (`redisConnection`) — existing Redis client (if Option A selected for Q1).
- `src/core/security/encryption.ts`, `src/core/security/link-token.ts`, `src/core/auth/tokens.ts`, `src/config/send-tracking-keys.ts` — extend/consolidate rather than build parallel stacks.
- `src/integrations/dns/fixture.resolver.ts` (`FixtureDnsResolver`) & `src/modules/domains/dns-checks/record-checker.ts` (`checkRecord`) — existing DNS fixture & multi-chunk DKIM verifier for AC #10.

---

## 5. Files / Modules to Create or Modify

### 5.1 New Files
| File | Responsibility |
|---|---|
| `src/core/security/crypto.ts` | Unified cryptographic façade behind one module: versioned symmetric encryption registry (`v1` = `aes-256-gcm`, text & buffer), pinned JWT sign/verify (`HS256` only), 256-bit CSPRNG token helper (`randomBytes(32)`), SHA-256 hex digest helper, and DKIM RSA-3072 keypair generator (`generateDkimKeyPair`). Pure `node:crypto` + existing `jsonwebtoken`; zero module imports (acyclic). |
| `src/core/security/crypto.test.ts` | Comprehensive unit tests for versioned encryption (new `v1:` + legacy decrypt + unknown version rejection + buffer fallback), JWT algorithm pinning (rejects `HS384`, `HS512`, `none`, `RS256`), 256-bit random tokens, SHA-256 hashes, and RSA-3072 DKIM keypair generation. |
| `src/core/http/pagination.test.ts` | Unit tests proving `buildPaginatedResult` returns last item of current page and `limit=1` over `N` rows yields `N` distinct rows with `skip: 1`. |
| `docs/security/crypto-inventory.md` | Complete post-quantum cryptographic inventory table (one row per callsite across `src/` + TLS/DKIM/SMTP notes + NIST FIPS 203/204/205 mapping + key generation instructions). |
| `docs/security/dkim-rotation.md` | Documented 4-phase DKIM rotation runbook (new selector → publish TXT with 255-byte chunking for RSA-3072 → verify & switch active selector → retire old selector) + localhost DNS fixture verification instructions. |
| `src/modules/domains/domains/dkim-rotation.test.ts` | Localhost DNS fixture verification test exercising RSA-3072 generation, multi-chunk TXT publish, dual-selector overlap, switch, and old-selector retirement via `FixtureDnsResolver` + `buildExpectedRecords` + `checkRecord`. |

### 5.2 Modified Files
| File | Changes |
|---|---|
| `src/core/http/pagination.ts` | Set `nextCursor` to `items[items.length - 1]?.id ?? null` after popping the extra lookahead row. |
| `src/modules/platform/support/support.repository.ts` | Update inline comment on `listTickets` (line 129) to reflect last-item cursor semantics (queries already use `skip: 1`). |
| `src/modules/mail/mailboxes/mailbox.repository.ts` | Fix manual `nextCursor` pop bug (use `buildPaginatedResult` or last item of current page) + add `{ id: "desc" }` tie-breaker in `orderBy` (pending Q4). |
| `src/modules/meetings/meetings/meeting.repository.ts` | Add `{ id: ... }` tie-breaker in `listForTenant` `orderBy` so `limit=1` pagination over identical `startsAt` rows is deterministic. |
| `src/modules/platform/notifications/notification.repository.ts` | Add `markAllRead(tenantId, userId, now)` (`updateMany` where `readAt: null`) and `countUnread(tenantId, userId)` (`count` where `channel: "in_app", readAt: null`). |
| `src/modules/platform/notifications/notification.inbox.service.ts` | Render `title` & `body` using **request locale** (`ctx.locale === "en" ? "en" : "ar"`, falling back to `"ar"`); compute `link: string | null` per item; add `markAllRead(ctx)` and `getUnreadCount(ctx)`. |
| `src/modules/platform/notifications/notification.controller.ts` | Add `markAllRead` and `unreadCount` controller methods. |
| `src/modules/platform/notifications/notification.routes.ts` | Register `GET /notifications/unread-count` and `POST /notifications/read-all` **before** `/notifications/:id/read`. |
| `src/modules/meetings/recordings/recording.service.ts` | Add `getActiveRecording(ctx, meetingId)` reusing `findMeetingWithCoHosts` + `findActiveByMeetingId`; include `meeting_id` in `recording.ready` notification `vars` (and update `recordingUrl` if confirmed in Q2). |
| `src/modules/meetings/recordings/recording.controller.ts` | Add `getActiveRecordingController`. |
| `src/modules/meetings/recordings/recording.routes.ts` | Register `GET /active` on `meetingRecordingRoutes` (`/api/v1/meetings/:id/recordings/active`). |
| `src/modules/meetings/recording-shares/recording-share.schemas.ts` | Add `listRecordingSharesQuerySchema` (`includeRevoked` boolean, default `false`, `.strict()`). |
| `src/modules/meetings/recording-shares/recording-share.repository.ts` | Update `listSharesForOwner` to accept `{ includeRevoked?: boolean }` and filter `AND rs.revoked_at IS NULL` by default. (If Q1=Option B, also add `sessionId` support in `insertRecordingView`.) |
| `src/modules/meetings/recording-shares/recording-share.service.ts` | (a) Deduplicate `/play` view logging per `(recordingId, sessionId)` (per Q1); (b) add `getRecordingSummary(ctx, recordingId)` without logging a view or signing a URL; (c) forward `includeRevoked` in `listShares`; (d) update `dispatchAccessRequestedOwnerNotifications` URL to `${frontendUrl}/meetings/${recording.meetingId}/recording?recording=${recording.id}` AND pass `tenantId: recording.tenantId` on `in_app` notify. |
| `src/modules/meetings/recording-shares/recording-share.controller.ts` | Add `getRecordingSummaryController`; forward validated query to `listShares`. |
| `src/modules/meetings/recording-shares/recording-share.routes.ts` | Register `GET /:id/summary` on `recordingShareRoutes`; attach `query: listRecordingSharesQuerySchema` on `GET /:id/shares`. |
| `src/config/env.ts` & `.env.example` | Enforce `>= 32` random bytes (reject `< 32` UTF-8 bytes and pure-hex `< 64` chars) on `JWT_SECRET`, `STAFF_JWT_SECRET`, `SUPPORT_JWT_SECRET`, `MEDIA_SERVER_WEBHOOK_SECRET`; reject dev defaults/weak repeated keys in production; reject placeholder Kashier keys when `PAYMENT_PROVIDER=kashier`; document secret generation commands in `.env.example`. |
| `src/core/security/encryption.ts` | Delegate to versioned `v1:` encryption/decryption in `src/core/security/crypto.ts` (preserving all existing exported signatures + exporting `isEncryptedValue` and `needsReencryption`). |
| `src/integrations/payments/card-token.ts` | Update `isEncryptedCardToken` to use `isEncryptedValue()` so both legacy `iv:tag:ct` and new `v1:iv:tag:ct` tokens decrypt properly. |
| `src/core/auth/tokens.ts` | Route all 7 sign/verify pairs through pinned `signJwt` / `verifyJwt` (`HS256`) and add `signSessionToken` / `verifySessionToken`. |
| `src/core/auth/staff-auth.ts` | Use pinned `signJwt` / `verifyJwt` (`HS256`). |
| `src/core/auth/support-token.ts` | Use pinned `signJwt` / `verifyJwt` (`HS256`). |
| `src/modules/identity/auth/auth.service.ts` | Replace 5 direct `jwt.sign` + 1 direct `jwt.verify` calls with `signSessionToken` / `verifySessionToken` from `src/core/auth/tokens.ts`. |
| `src/modules/identity/otp/otp.service.ts` | Replace direct `jwt.sign` with `signSessionToken`. |
| `src/modules/identity/personal/personal.service.ts` | Replace 2 direct `jwt.sign` calls with `signSessionToken`. |
| `src/modules/meetings/waiting-room/waiting-room.service.ts` | Use pinned `signJwt` / `verifyJwt` (`HS256`) with existing `issuer`/`audience`. |
| `src/modules/send/api-keys/api-key.service.ts` | Raise random entropy from `crypto.randomBytes(16)` (128-bit) to `crypto.randomBytes(32)` (256-bit) via `generateRandomTokenHex(32)`. |
| `src/modules/domains/domains/domain.service.ts`, `domain-registration.leaf.ts`, `domains.public.ts` | Replace inline RSA-2048 `generateKeyPairSync` calls with shared `generateDkimKeyPair()` (RSA-3072) from `src/core/security/crypto.ts`. |
| Test suites & test setup | Update `tests/setup/jest-env.ts`, `src/config/env.test.ts`, `src/core/http/create-app.test.ts`, `src/core/security/encryption.test.ts`, `src/integrations/payments/card-token.test.ts`, `src/modules/send/api-keys/api-key.service.test.ts`, `src/modules/platform/notifications/*.test.ts`, `src/modules/platform/support/*.test.ts`, `src/modules/mail/contacts/*.test.ts`, `src/modules/mail/mailboxes/*.test.ts`, `src/modules/meetings/recordings/*.test.ts`, `src/modules/meetings/recording-shares/*.test.ts`, `src/core/auth/*.test.ts`. |

---

## 6. Integrations and Dependencies

- **NPM Dependencies:** Zero new packages (Requirement #11). Uses only Node.js built-in `node:crypto` alongside existing `jsonwebtoken` and `argon2`.
- **Module Boundary & Circular Dependency Safety (`npm run check:circular` = 0):**
  - `src/core/security/crypto.ts` imports only `node:crypto`, `jsonwebtoken`, and `src/config/env.ts` (leaf layer).
  - `src/core/security/encryption.ts` and `src/core/auth/tokens.ts` import `src/core/security/crypto.ts`.
  - No cross-module internal imports added: `recordings` and `recording-shares` stay inside `src/modules/meetings/`; `domains` imports only `src/core/security/crypto.ts`.
- **Redis (`redisConnection`):** Reused for `/play` session view dedupe if Q1 Option A is approved; gracefully degrades (fail-open) if Redis is unavailable so playback is never blocked.
- **DNS Fixture (`FixtureDnsResolver`):** Reused in `dkim-rotation.test.ts` and localhost verification for AC #10 (no live external DNS calls needed).

---

## 7. Database and Prisma Schema Changes

- **With Q1 Option A (Recommended — Redis session view dedupe) & Q5 Option A (Documented DKIM rotation):**
  - **Zero Prisma schema changes, zero migrations, zero seed changes required.**
  - All 6 encrypted columns (`subscriptions.kashier_card_token`, `domains.dkim_private_key_enc`, `users.twofa_secret_enc`, `staff_users.twofa_secret_enc`, `mail_migrations.login_enc`, `send_webhooks.secret_enc`) are already `@db.Text`, easily accommodating `v1:` and RSA-3072 PEM keys.
  - `send_api_keys.key_hash` is `@db.Char(64)` (SHA-256 hex), unchanged by raising plaintext key entropy from 128 to 256 bits.
  - `domains.dkim_public_key` and `domain_dns_records.expected_value`/`found_value` are `@db.Text`, accommodating RSA-3072 base64 (~564 chars).
  - `recording.ready` `in_app` templates (`ar` and `en`) are already present in `prisma/seed/platform.seed.ts`. (Note: databases seeded prior to the cloud-recordings feature need `db:seed` via a separately approved gate if those template rows are missing.)
- **If Q1 Option B is chosen instead:**
  - Prepare (do not execute in Stage 2) a Prisma schema change on `RecordingView` (`sessionId String? @map("session_id") @db.Char(36)` + `VIRTUAL` `view_session_key` UNIQUE index) and corresponding MySQL migration SQL + `prisma/README.md` entry, requiring a separately approved Pre-PR Verification Gate before merge.

---

## 8. API Endpoints and Validation Changes

### 8.1 New Endpoints

| Method | Full Mounted Path | Auth & Guards | Validation (`.strict()`) | Success Response |
|---|---|---|---|---|
| `GET` | `/api/v1/notifications/unread-count` | `requireAuth`, `requireStatus("read-only")` *(or `"full"`, per Q2)* | None | `200 { unreadCount: number }` |
| `POST` | `/api/v1/notifications/read-all` | `requireAuth`, `requireStatus("full")` | None | `200 { updatedCount: number, readAt: string }` |
| `GET` | `/api/v1/recordings/:id/summary` | `requireAuth`, `requireStatus("read-only")` *(viewer + owner allowlisted)* | `params: recordingIdParamSchema` | `200 { canDownload: boolean, playable: boolean, recording: { id, meetingId, meetingTitle, status, startedAt, endedAt, durationSeconds, sizeBytes, ownerName } }` |
| `GET` | `/api/v1/meetings/:id/recordings/active` | `requireAuth`, `requireStatus("read-only")`, `requireRole("mail.own")` *(scope per Q3)* | `params: meetingIdParamSchema` | `200 { active: boolean, recording: { id, meetingId, startedBy, status, startedAt } \| null }` |

### 8.2 Modified Endpoints

| Method | Full Mounted Path | Behavioral Change |
|---|---|---|
| `GET` | `/api/v1/notifications` | Renders `title` and `body` in **request locale** (`ctx.locale` with `ar` fallback); adds `link: string \| null` on each item; fixes cursor pagination row-drop (`nextCursor` = last returned item). |
| `GET` | `/api/v1/support/tickets`, `/admin/v1/support/tickets`, `/api/v1/mail/contacts`, `/api/v1/domains`, `/api/v1/meetings`, `/api/v1/mail/mailboxes` | Fixes cursor pagination row-drop (`nextCursor` = last returned item; no schema/envelope shape change). |
| `GET` | `/api/v1/recordings/:id/play` | Deduplicates `recording_views` (`action = 'view'`) to 1 row per viewer session (`ctx.actor.sessionId`); response shape unchanged. |
| `GET` | `/api/v1/recordings/:id/shares` | Adds optional `.strict()` query `?includeRevoked=true\|false` (default `false`); hides revoked shares (`revoked_at IS NOT NULL`) by default. |
| `POST` | `/api/v1/recordings/:id/access-requests` | Side-effect change only: owner email & `in_app` `recording_url` now links to `${FRONTEND_URL}/meetings/${meetingId}/recording?recording=${recordingId}`, and `in_app` dispatch includes `tenantId`. |

---

## 9. Authentication, Authorization, Security, and Tenant Isolation

- **Notifications (`read-all`, `unread-count`, `list`):**
  - Strictly scoped to `where: { tenantId: ctx.actor.tenantId, userId: ctx.actor.userId, channel: "in_app" }`. Never trusts client-supplied `tenantId` or `userId`.
  - Viewer accounts (`tenantId === undefined`) return `404` / empty safely, matching existing `NotificationInboxService`.
- **Recordings (`/summary`, `/play`, `/active`, `/shares`):**
  - `GET /api/v1/recordings/:id/summary` uses the exact same `checkRecordingAccess` allowlist as `/play`: returns `403 RECORDING_ACCESS_DENIED` with `{ canRequestAccess: true, hasPendingRequest }` and **zero recording metadata** when unauthorized, `403 RECORDING_UNAVAILABLE` when owning tenant is suspended/cancelled/deleted/blocked, and `404` when recording does not exist.
  - `GET /api/v1/meetings/:id/recordings/active` binds `meetings.tenant_id = ctx.actor.tenantId` first (cross-tenant → `404`); enforces caller role/ownership (per Q3).
  - `GET /api/v1/recordings/:id/shares` remains tenant-scoped owner-only (`requireRole("mail.own")` + `meetings.tenant_id = actor.tenantId` + `hostUserId === actor.userId`).
- **Cryptographic Hardening:**
  - All JWT verifiers pin `algorithms: ["HS256"]`, blocking algorithm confusion (`none`, `RS256` with HMAC secret, `HS384`/`HS512` downgrade/mismatch).
  - `env.ts` fails closed at startup if any HMAC/AES key has `< 32` random bytes (including 32-hex-char 16-byte mistakes) or uses dev defaults in production.
  - Encrypted values never leak plaintext or keys in errors or logs; version prefix `v1:` is non-secret metadata.
  - API keys raised to 256-bit CSPRNG entropy (`crypto.randomBytes(32)`); only SHA-256 hash stored, plaintext revealed strictly once on creation.

---

## 10. Concurrency Risks, Invariants, Locking (`L1` → `L8`), Constraints, and Retry Strategy

1. **Concurrent `/play` refreshes in the same session (Race Condition):**
   - *Invariant:* At most 1 `recording_views` (`action = 'view'`) row per `(recording_id, session_id)`.
   - *Risk:* Two parallel tab loads or rapid browser refreshes calling `GET /play` simultaneously could pass a non-atomic check-then-insert and write 2 rows.
   - *Protection:*
     - Under **Q1 Option A (Redis):** Single atomic `SET recording:view-dedupe:<recordingId>:<sessionId> 1 EX <ttl> NX` executes before `insertRecordingView`; only the single winner (`"OK"`) inserts the DB row. If `insertRecordingView` throws, delete the Redis key (compare-and-delete) so a subsequent retry can record the view without leaking the signed URL.
     - Under **Q1 Option B (MySQL):** `UNIQUE` index on `VIRTUAL` `view_session_key` enforces uniqueness at InnoDB level; concurrent duplicate insert is cleanly absorbed (`INSERT IGNORE` / `P2002`).
   - *Test:* Parallel `Promise.all([playRecording(...), playRecording(...)])` with same `sessionId` proves exactly 1 view row is inserted.
2. **Concurrent `POST /api/v1/notifications/read-all`:**
   - *Invariant:* `read_at` is stamped once (`WHERE read_at IS NULL`); concurrent calls are idempotent and never overwrite an earlier `read_at`.
   - *Protection:* Single atomic `db.notification.updateMany({ where: { tenantId, userId, channel: "in_app", readAt: null }, data: { readAt: now } })`. No row locks across multiple tables needed.
3. **InnoDB Lock Order (`L1` → `L8`):**
   - No new multi-table locking transactions are introduced; existing lock orders in `recording-share.service.ts` and `domain.service.ts` remain untouched.
4. **Pagination stability under concurrent writes:**
   - Using `last returned item + skip: 1` with deterministic `ORDER BY (primary_sort, id)` ensures stable keyset stepping even if the `(limit+1)`th item changes between requests.

---

## 11. Error Handling, Logging, and Background-Job Behavior

- **Error Envelope:** All new/modified routes return standard `AppError` `{ code, message, details }` localized via `errorHandler`.
- **Logging Hygiene:** Never log raw JWTs, secrets, encryption keys, plaintext encrypted payloads, API keys, or DKIM private keys. Existing Pino redaction paths in `src/core/logger/logger.ts` remain intact.
- **Background Jobs:**
  - `recording.service.ts` `recording.ready` post-commit notification dispatch remains best-effort in isolated `try/catch` (never rolls back saved recordings).
  - `recording-share.service.ts` `recording.access_requested` post-commit notification dispatch remains best-effort in isolated `try/catch`, now passing `tenantId: recording.tenantId` so `in_app` rows persist cleanly.
  - No new BullMQ queues or scheduled jobs introduced.

---

## 12. Automated Testing Strategy

All Stage 2 tests run offline (no DB migrations, no `prisma generate`, no live DB writes):
1. **Pagination (`pagination.test.ts` + module tests):**
   - `limit=1` over `N=5` rows returns 5 distinct rows with zero skips/duplicates across `buildPaginatedResult`, `notification.inbox.test.ts`, `support.service.test.ts`, `contact.service.test.ts`, `domain.service.test.ts`, `meeting.service.test.ts`, and `mailbox.repository` / `mailbox.service.test.ts`.
2. **Notifications (`notification.inbox.test.ts`, `notification.routes.test.ts`):**
   - Request locale rendering (`Accept-Language: ar` vs `en`, including `recording.ready` readable text in both `ar` and `en` even when DB row `locale` differs).
   - `link` extraction for `recording.ready`, `recording.access_requested`, `billing.cancel_delete_notice_*`, mapped keys, and unknown keys (`null`).
   - `POST /api/v1/notifications/read-all` (stamps unread only, idempotent repeat returns `updatedCount: 0`, cross-tenant/cross-user isolation).
   - `GET /api/v1/notifications/unread-count` (accurate tenant+user+`in_app` unread count, zero for other users).
3. **Recordings (`recording.service.test.ts`, `recording.routes.test.ts`, `recording-share.service.test.ts`, `recording-share.routes.test.ts`):**
   - `/play` same `sessionId` repeated & parallel calls → 1 view row; different `sessionId` → 2nd view row; `/download` still logs download.
   - `GET /api/v1/recordings/:id/summary` → authorized viewer & owner get summary with 0 views logged and 0 signed URLs issued; non-ready recording returns `playable: false`; unauthorized caller gets `403 RECORDING_ACCESS_DENIED` with zero metadata.
   - `GET /api/v1/meetings/:id/recordings/active` → returns active recording when running, `{ active: false, recording: null }` when idle, `404` cross-tenant, `403` unauthorized.
   - `GET /api/v1/recordings/:id/shares` → hides revoked shares by default; `?includeRevoked=true` includes them; invalid query param rejected with `422`.
   - `POST /api/v1/recordings/:id/access-requests` → email and `in_app` notifications carry `${FRONTEND_URL}/meetings/${meetingId}/recording?recording=${recordingId}` and `tenantId`.
4. **Permissions Regression (`me.permissions.test.ts`, `me.routes.test.ts`):**
   - Re-run untouched PR #107 suites to confirm AC #4 & #5 stay green.
5. **Post-Quantum Crypto (`crypto.test.ts`, `encryption.test.ts`, `card-token.test.ts`, `env.test.ts`, `tokens.test.ts`, `staff-auth.test.ts`, `support-token.test.ts`, `waiting-room.service.test.ts`, `api-key.service.test.ts`, `dkim-rotation.test.ts`):**
   - `envSchema.safeParse` rejects 16-byte raw & 16-byte hex (`32` hex chars) `JWT_SECRET`, `STAFF_JWT_SECRET`, `SUPPORT_JWT_SECRET`, `MEDIA_SERVER_WEBHOOK_SECRET`, and `ENCRYPTION_KEY`.
   - `encrypt`/`encryptBuffer` emit `v1:`; `decrypt`/`decryptBuffer`/`decryptCardTokenForCharge` decrypt both `v1:` and pre-change unversioned values; unknown versions throw.
   - `verifyAccessToken`, `verifyStaffAccessToken`, `verifySupportToken`, `verifySessionToken`, `verifyGuestSessionToken` reject tokens signed with `HS512`, `HS384`, `alg: "none"`, or `RS256`.
   - `api-key.service` generates `mr_live_<64 hex>` / `mr_test_<64 hex>` (256-bit) and `api-key-auth` accepts both 32-hex legacy and 64-hex new keys.
   - `dkim-rotation.test.ts` exercises RSA-3072 keypair generation + full 4-step rotation (new selector, publish multi-chunk TXT, dual-selector verify & switch, retire old selector) on localhost via `FixtureDnsResolver`.
6. **Mandatory Offline Quality Gates:**
   - `npx prisma validate`
   - `npm run check:circular` (`0` cycles)
   - `npm run typecheck`
   - `npm run lint`
   - `npm run build`
   - All targeted Jest suites (plus `docs/postman/Mail-Real all team.postman.json` JSON parse validation).

---

## 13. Documentation Deliverables (Stage 2)

1. `docs/security/crypto-inventory.md` — full post-quantum cryptographic inventory & key generation guide.
2. `docs/security/dkim-rotation.md` — DKIM rotation runbook + localhost DNS fixture verification log.
3. `.env.example` — updated secret examples (32-byte hex) and generation commands.
4. `docs/postman/Mail-Real all team.postman.json` — minimal, JSON-validated additions/updates for the 4 new endpoints (`unread-count`, `read-all`, `recordings/:id/summary`, `meetings/:id/recordings/active`) and `GET /recordings/:id/shares?includeRevoked=false`.
5. `AGENT/project-context/AUTHENTICATION_AND_SECURITY.md`, `AGENT/project-context/API_ARCHITECTURE.md`, `AGENT/project-context/NOTIFICATIONS.md`, `AGENT/project-context/KNOWN_LIMITATIONS_AND_RISKS.md` — updated to reflect observed changes (including closing the `MailboxRepository.list` cursor risk if Q4 approved).
6. `AGENT/features/api-fixes-and-post-quantum-crypto/IMPLEMENTATION_REPORT.md` — full report including the 4 mandatory history sections (`Questions & Answers`, `Problems Encountered & Resolutions`, `Decisions & Changes History`, `All Changes & Modifications History`).
7. `AGENT/PR/api-fixes-and-post-quantum-crypto.md` — full 10-section PR description.
8. `AGENT/features/api-fixes-and-post-quantum-crypto/HANDOFF.md` — updated with verified Stage 2 facts before stopping.

---

## 14. Implementation Order and Dependencies

1. **Pre-Implementation Git Step (after explicit Stage 1 approval):** Resolve uncommitted `docs/postman/` diff per user instruction (Q6), run `git fetch origin main`, and create the user-named feature branch from `origin/main`.
2. **Core Crypto & Env Foundation (no cross-module deps):**
   - `src/config/env.ts` + `.env.example` + test env fixtures (`jest-env.ts`, `env.test.ts`, `create-app.test.ts`).
   - `src/core/security/crypto.ts` + `src/core/security/encryption.ts` + `src/integrations/payments/card-token.ts` + unit tests.
   - Pinned JWT helpers in `src/core/auth/tokens.ts`, `staff-auth.ts`, `support-token.ts`, `auth.service.ts`, `otp.service.ts`, `personal.service.ts`, `waiting-room.service.ts` + unit tests.
   - 256-bit API key entropy in `src/modules/send/api-keys/api-key.service.ts` + tests.
   - DKIM RSA-3072 consolidation (`domain.service.ts`, `domain-registration.leaf.ts`, `domains.public.ts`) + `docs/security/dkim-rotation.md` + `dkim-rotation.test.ts` (tried once on localhost with `FixtureDnsResolver`).
   - Author `docs/security/crypto-inventory.md` verified by full-repo grep.
3. **Pagination Unification:**
   - `src/core/http/pagination.ts` + `support.repository.ts` + `mailbox.repository.ts` + `meeting.repository.ts` + `pagination.test.ts` and module pagination tests (`limit=1` over `N` rows).
4. **Notifications Fixes & Endpoints:**
   - `notification.repository.ts` → `notification.inbox.service.ts` → `notification.controller.ts` → `notification.routes.ts` + unit & route tests (`ar`/`en` request locale, `recording.ready`, `link`, `read-all`, `unread-count`).
5. **Recordings & Recording Shares Fixes & Endpoints:**
   - `recording.service.ts` → `recording.controller.ts` → `recording.routes.ts` (`GET /meetings/:id/recordings/active` + `recording.ready` vars).
   - `recording-share.schemas.ts` → `recording-share.repository.ts` → `recording-share.service.ts` → `recording-share.controller.ts` → `recording-share.routes.ts` (`/play` session dedupe, `GET /summary`, hide revoked shares by default, access-request link & `tenantId` fix) + unit/route/concurrency tests.
6. **Verification & Documentation:**
   - Run `npx prisma validate`, `npm run check:circular`, `npm run typecheck`, `npm run lint`, `npm run build`, and all relevant Jest suites (including PR #107 `me.permissions` suites).
   - Update `docs/postman/Mail-Real all team.postman.json` (and validate JSON), `AGENT/project-context/`, `IMPLEMENTATION_REPORT.md`, `AGENT/PR/api-fixes-and-post-quantum-crypto.md`, and `HANDOFF.md`.
   - Stop before any Git commit, push, or database operation.

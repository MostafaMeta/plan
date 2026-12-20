# Task Handoff — Workspace API Fixes, Notifications, Recordings & Post-Quantum Crypto

**Last Updated:** 2026-12-20 15:10 +02:00  
**Current Status:** Awaiting Approval  
**Current Workflow:** Stage 1  
**Last Updated By:** Current task agent

## 1. Task Objective
- Fix Workspace API bugs/gaps (full-repo cursor pagination drop-row defect, notifications locale/link/`read-all`/`unread-count`, recordings DB-backed `/play` session dedupe, `/summary`, `/meetings/:id/recordings/active`, hiding revoked shares by default, access-request link).
- Confirm `GET /api/v1/me` permissions (Req #4 & #12) remain complete on `origin/main` (PR #107, `b99a807`).
- Deliver post-quantum cryptography inventory (`docs/security/crypto-inventory.md`), encoding-aware 32-byte secret enforcement in `env.ts`, pinned `HS256` JWTs across all 4 JWT files, versioned `v1:` encryption at rest with legacy fallback + `card-token.ts` update, 256-bit Send API keys, RSA-3072 DKIM keygen + `docs/security/dkim-rotation.md` + local `FixtureDnsResolver` test, zero new npm dependencies.
- Authoritative plan: `AGENT/features/api-fixes-and-post-quantum-crypto/IMPLEMENTATION_PLAN.md`.

## 2. Current State
- Stage 1 discovery and plan revision are complete against freshly fetched `origin/main` (`d2c8a24`).
- Last completed step: Verified clean Git state, fetched `origin/main` (`7c86895..d2c8a24`), verified Webmail merge, completed full-repo pagination audit (found 9 broken sites including `invitation.repository.ts`), completed Q3-A authorization audit, verified Q1 Option B MySQL 8.0.16+ schema/migration design, and updated `IMPLEMENTATION_PLAN.md` + `HANDOFF.md`.
- Current stage and approval boundary: **Stage 1 — Hard Stop.** Waiting for (1) Q3-A confirmation on two sub-details (`meetings_enabled` gate and `403` vs `404` for unauthorized same-tenant members), (2) the exact new feature branch name, and (3) explicit Stage 2 approval.

## 3. Completed Work
- Verified Git workspace state: clean working tree on `feat/abuse-fraud-reports` (`4c65c8a`), all 11 pre-existing stashes intact, `origin/main` fetched to `d2c8a24` with `src/modules/mail/messages/` and PR #110/#111 merged.
- Completed full-repository pagination audit across `origin/main` (`d2c8a24`): identified **9 broken occurrences** (`pagination.ts`, `notification.repository.ts`, `support.repository.ts` ×2, `contact.service.ts`, `domain.repository.ts`, `meeting.repository.ts` [+ missing tie-breaker], `mailbox.repository.ts` [+ missing tie-breaker], `invitation.repository.ts`), **6 already-correct `skip: 1` sites**, and **25+ already-correct keyset-SQL sites**.
- Completed Q3-A authorization audit of `permissions.ts`, `require-role.ts`, `meeting.routes.ts`, `meeting.service.ts`, `participant.routes.ts`, `participant.service.ts`, `recording.routes.ts`, and `recording.service.ts`.
- Verified `origin/main` (`d2c8a24`) crypto callsites: reduced JWT files from 7 to **4** (`tokens.ts` ×8 pairs, `staff-auth.ts`, `support-token.ts`, `waiting-room.service.ts`), plus newly landed `abuse.service.ts` HMAC-SHA256 and `message.service.ts` SHA-256.
- Updated `IMPLEMENTATION_PLAN.md` and `HANDOFF.md` only. Zero source, schema, migration, test, Postman, or branch modifications performed.

## 4. Remaining Work
- Receive user confirmation on Q3-A sub-details, exact feature branch name, and explicit Stage 2 approval.
- Pre-implementation Git workflow: verify target branch does not exist locally/remotely, `git fetch origin main`, `git checkout -b <exact-branch> origin/main`.
- Stage 2 implementation, offline tests, prepared-only Q1 Option B schema + migration SQL (`20261224120000_recording_views_session_dedupe`), Postman update, project-context updates, `IMPLEMENTATION_REPORT.md`, `AGENT/PR/api-fixes-and-post-quantum-crypto.md`, and `HANDOFF.md`.
- Separately approved **Pre-PR Verification Gate** (required by Q1 Option B for `prisma migrate deploy`, `prisma generate`, and real MySQL 8.0.16+ verification of `recording_views.view_session_key`).
- Separately approved Stage 3 Git commit/push (exact commit message required).

## 5. Decisions and Questions
- **Confirmed User Decisions (Authoritative):**
  - **Q1:** Option B — Database-level uniqueness (`recording_views.session_id` + `VIRTUAL` `view_session_key` + `UNIQUE INDEX`, DB as sole concurrency guard, no Redis fallback, preserves legacy `NULL` rows, requires prepared migration + Pre-PR Gate).
  - **Q2-A:** Derive notification `link` strictly from validated configured frontend-origin URLs in `templateData` → relative path, `null` otherwise (no template-key route map fallback).
  - **Q2-B:** `recording.ready` links to `/meetings/:meetingId/recording?recording=:id` using trusted IDs; safe backward-compatible handling for older rows lacking `meeting_id`; consistent with `recording.access_requested`.
  - **Q2-C:** `POST /api/v1/notifications/read-all` (`requireStatus("full")`, `200 { updatedCount, readAt }`); `GET /api/v1/notifications/unread-count` (`requireStatus("read-only")`, `200 { unreadCount }`).
  - **Q3-A:** `GET /api/v1/meetings/:id/recordings/active` — Tenant Owner/Admin + Host/Co-host only (NOT all `MeetingParticipant`s, NOT viewers); reuses `findActiveByMeetingId`; `200 { active, recording }`.
  - **Q3-B:** `GET /api/v1/recordings/:id/summary` — reuses `checkRecordingAccess`, `200 { canDownload, playable, recording: { id, meetingId, meetingTitle, status, startedAt, endedAt, durationSeconds, sizeBytes, ownerName } }`, `200` + `playable: false` on non-ready states, zero metadata on `403`, zero views, zero signed URLs.
  - **Q4:** Full-repository pagination fix across all affected locations + deterministic `id` tie-breakers + complete audit list.
  - **Q5-A:** Encoding-aware `>= 32` actual decoded key-material bytes on all 6 secret env vars + reject weak/dev defaults in Production + `crypto.randomBytes(32)` generation guide.
  - **Q5-B:** Option A — DKIM RSA-3072 keygen + `docs/security/dkim-rotation.md` + local `FixtureDnsResolver` test only (no new DB columns/HTTP endpoints; document non-PQ ecosystem limitation).
- **Pending Questions Requiring User Confirmation:**
  1. **Q3-A sub-details (`GET /api/v1/meetings/:id/recordings/active`):**
     - (a) Skip `users.meetings_enabled` / `recording.enabled` on this read-only status endpoint (recommended) vs enforce `assertMeetingsEnabledForRole` for non-owner/admin hosts/co-hosts?
     - (b) Return `403 FORBIDDEN` (recommended, matching sibling `/meetings/:id/recordings/estimate` & `/stop`) vs `404 NOT_FOUND` (matching `GET /meetings/:id` & `GET /recordings/:id`) for an unauthorized same-tenant member?
  2. **Exact feature branch name** to create from fetched `origin/main` + **explicit Stage 2 approval**.

## 6. Approvals and Restrictions
- **Explicitly approved:** Stage 1 discovery, plan update, and `git fetch origin main` (Q6 prerequisite verification).
- **Not yet authorized:** Creating/switching Git branches, Stage 2 implementation, any database/Prisma operations (`prisma migrate`, `prisma generate`, `db:seed`, `db push`), Pre-PR Verification Gate, Stage 3 commit/push, Stage 4 HTTP E2E.

## 7. Git State
- **Current branch:** `feat/abuse-fraud-reports`
- **HEAD commit:** `4c65c8a` (`feat(platform): implement abuse and fraud reports queue`)
- **Fetched `origin/main` commit:** `d2c8a24` (`Merge pull request #111 from metasoftware-2030/feat/personal-api-gaps-and-auth-fixes`)
- **Working-tree status:** Clean (zero modified or untracked tracked files; `AGENT/features/api-fixes-and-post-quantum-crypto/IMPLEMENTATION_PLAN.md` and `HANDOFF.md` are under gitignored `AGENT/`).
- **Stashes:** 11 pre-existing stashes (`stash@{0}`..`stash@{10}`), all intact.
- **Commit/push status:** Not committed, not pushed.

## 8. Verification Results
- **Commands executed (read-only + approved `git fetch origin main`):** `git branch --show-current`, `git rev-parse --short HEAD`, `git status --short --branch`, `git stash list`, `git fetch origin main` (exit 0: `7c86895..d2c8a24`), `git log`, `git ls-tree`, `git diff --stat`, `git grep`, `git show`.
- **Not executed (Stage 1 boundary):** No build, lint, typecheck, Jest, Prisma, or DB commands executed.

## 9. Blockers and Risks
- **Pre-PR Verification Gate required by Q1 Option B:** Adding `recording_views.session_id` + `VIRTUAL` `view_session_key` UNIQUE index requires a prepared MySQL 8.0.16+ migration (`20261224120000_recording_views_session_dedupe`) that cannot be applied or verified against live MySQL during Stage 2.
- **Q3-A authorization ambiguity:** Must confirm whether unauthorized same-tenant members get `403` vs `404` and whether `meetings_enabled` is skipped on this read-only check before implementing.
- **Missing feature branch name:** User has not yet provided the exact branch name; must not invent one.

## 10. Next Permitted Action
- Wait for user confirmation on Q3-A sub-details, exact feature branch name, and explicit Stage 2 approval.
- Once received: verify target branch does not exist locally/remotely, `git fetch origin main`, `git checkout -b <exact-branch> origin/main`, and begin Stage 2 implementation.

## 11. Evidence and References
- Plan: `AGENT/features/api-fixes-and-post-quantum-crypto/IMPLEMENTATION_PLAN.md`
- Verified `origin/main` commits: `d2c8a24` (PR #111), `8bd7db4` (PR #110), `b99a807` (PR #107).
- Inspected migrations/docs: `prisma/migrations/20261215120000_meetings_recording_shares/migration.sql`, `prisma/README.md` §§41–45, `src/core/auth/permissions.ts`, `src/core/auth/require-role.ts`, `src/modules/meetings/*`, full-repo `origin/main` pagination & crypto greps.

## 12. Handoff Notes
- `origin/main` moved from `874c297` to `d2c8a24` since initial Stage 1 review; `IMPLEMENTATION_PLAN.md` has been synchronized against `d2c8a24` (including `signSessionToken`/`verifySessionToken` in `tokens.ts`, `isLoopbackHttpUrl` in `env.ts`, `abuse.service.ts` HMAC, `message.service.ts` SHA-256, `invitation.repository.ts` pagination bug, and migration sort order after `20261223120000`).
- Do NOT create any branch or modify any code until the user explicitly supplies the branch name and authorizes Stage 2.

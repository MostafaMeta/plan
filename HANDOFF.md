# Task Handoff — Workspace Hardening, Contract Alignment & Staging Integrations

**Last Updated:** 2026-12-28 13:20:00 +02:00
**Current Status:** Awaiting Approval
**Current Workflow:** Stage 1
**Last Updated By:** Current task agent

## 1. Task Objective
- Remediate Workspace live-testing findings (`W1–W8`, `W12` / Audit §9) bounded strictly by confirmed user decisions `Q1–Q8` and `N1–N9`.
- Authoritative plan: `AGENT/features/workspace-hardening-and-staging-integrations/IMPLEMENTATION_PLAN.md` (Revision 3).
- Relevant references: BRD v1.8 (`BR-01`, `BR-03`, `BR-12`, `BR-21`, `BR-26`, §6.1, §7, §15, §16, §25, §26, §34, `FR-VWR-05`), Auth Proposal v4, Schema Lessons, `prisma/README.md`, and `AGENT/project-context/*`.

## 2. Current State
- Stage 1 Revision 3 is **complete**: all `Q1–Q8` and `N1–N9` decisions are recorded verbatim in `IMPLEMENTATION_PLAN.md`, and targeted verification checks requested in `N1`, `N2`, `N3`, `N5`, `N6.4`, and `N9` have been completed against actual source files.
- Last completed step: Updated `IMPLEMENTATION_PLAN.md` (Revision 3) and this `HANDOFF.md`, explicitly flagging the remaining micro-rules/blockers (`O1` group lifecycle details, `O2` absence of any existing `mailQuotaGb` max platform setting, `O3` exact Starter copy confirmation, `O4` external client confirmation) without inventing business rules.
- Current approval boundary: **Stage 1 Hard Stop** — awaiting confirmation of `O1–O4`, explicit Stage 1 approval, and the exact feature branch name. **Stage 2 has NOT started.**

## 3. Completed Work
- Recorded all final user decisions `Q1–Q8` and `N1–N9` in `IMPLEMENTATION_PLAN.md` (Revision 3) and synchronized all 14 sections + Free Context Notes.
- Executed additional read-only source verifications for `N1–N9`:
  - `src/core/logger/logger.ts` (L56–112): confirmed `totpCode` is in `COMMON_SENSITIVE_KEYS` but missing from `NESTED_SENSITIVE_KEYS` / `req.body.totpCode` → added to plan §5, §9, §11, §12.
  - `src/modules/platform/settings/setting.schemas.ts` (L1–326), `prisma/seed/platform.seed.ts`, `src/modules/mail/mailboxes/mailbox.invitation.ts` (L15–75): confirmed **zero** existing `platform_settings` key sets a max `mailQuotaGb` (authoritative cap is `storage_pools.total_bytes`; DB column is signed 32-bit `INT`) → flagged as `O2` instead of hardcoding/inventing a limit.
  - `src/modules/identity/invitations/invitation.service.ts` (L495–575) & `invitation.repository.ts` (L593–620): confirmed `acceptInvitation` already locks `L0 tenants` and checks `expiresAt > now`, but lacks an `activeUsers < mailboxes.max` check before activation → added under `N3-B`.
  - `src/modules/mail/mailboxes/mailbox.service.ts` (L540–635): verified lock order `L0 tenants → L1 domains → L2 storage_pools → L4 → L5` for `POST /mail/mailboxes` with zero circular imports via existing `this.deps.identity` DI.
  - Repo-wide docs search (`docs/`, `AGENT/`): confirmed zero documented mobile/external callers of `POST /api/v1/support/tickets` in this repository (`O4`).
- Zero modifications outside `IMPLEMENTATION_PLAN.md` and `HANDOFF.md`.

## 4. Remaining Work
- Confirm remaining open micro-rules/verifications (`O1`, `O2`, `O3`, `O4`) and obtain explicit Stage 1 approval + exact feature branch name.
- Pre-implementation Git workflow (`git fetch origin main` + `git checkout -b <branch> origin/main`).
- Stage 2 implementation, offline checks, Postman updates, `IMPLEMENTATION_REPORT.md`, `AGENT/PR/workspace-hardening-and-staging-integrations.md`, `AGENT/api/testing/`, and `AGENT/project-context/` updates.
- Separately approved **Pre-PR Verification Gate** (`prisma migrate deploy`, `prisma generate`, `npm run db:seed`, real DB/Redis integration tests).
- Separately approved **Stage 4** live HTTP E2E (if requested) and **Stage 3** Git commit & push.

## 5. Decisions and Questions
- **Confirmed User Decisions (Final — `Q1–Q8` + `N1–N9`):**
  - `Q1.1 + N1-A`: Group-based explicit linking (`account_link_groups` + `account_link_members`), company accounts only (Viewers excluded), `POST /me/accounts/link` (credentials + 2FA, `409 ACCOUNT_ALREADY_LINKED` on existing group merge), `DELETE /me/accounts/:userId/link`.
  - `Q1.2 + N2-A`: Inline `{ userId, totpCode? }` on `POST /auth/switch-account` verified against **target secret**, never logged, old session preserved on error, `403 TWOFA_REQUIRED` (`reasonCode: "TWOFA_SETUP_REQUIRED"` when mandatory & unconfigured), `401 CODE_WRONG` (rate-limited), `403 PASSWORD_RESET_REQUIRED` on `!FORCED_RESET!`, no reuse of login `twofa_challenge_token`.
  - `Q1.3` & `Q1.4`: `{ role, product, companyKind, redirectTo }`, atomic session replacement, sorted `L5` lock, device reuse without SMS OTP, HttpOnly cookie rotation, dual-tenant audit.
  - `Q2 + N3-B`: Unified seat count (`active` + unexpired `invited` `expiresAt > now`) under `mailboxes.max` (no `users.max`); `409` on `deleted`/`invited` → `active`; guard expired-invite `resendInvitation` (`L0`), `POST /mail/mailboxes` (`L0 → L1 → L2`), and `acceptInvitation` (`L0`); `403 PLAN_USER_LIMIT_REACHED { key: "mailboxes.max", limit, current, invited }`.
  - `Q3 + N4-A`: Worker-driven DNS; claim redaction across all `verifyDomain` paths (`TXT_VERIFY` only when `isUnverifiedClaim`); `200 { ..., verificationState: "retry_queued", queued }` on `failed`; `409 DOMAIN_VERIFICATION_PENDING` when pending or `lastCheckedAt === null`; `409 DNS_RECORDS_MISSING` (`verificationState: "checked"`, `lastCheckedAt`, **all authorized records**) only after actual worker check; `409 DOMAIN_ALREADY_ACTIVE` / `reasonCode: "DOMAIN_ALREADY_VERIFIED"` when verified.
  - `Q4 + N5-A`: Lockstep FE deployment; `201 { success: true, data: { ticket, messages: [initialMessage] } }`; Postman & contract tests updated; no OpenAPI file; no compatibility header unless external uncoordinated client surfaces.
  - `Q5 + N7-A`: Preserve existing AuthZ rules; exempt `"reasonCode"` from `errorHandler` translation; `requireRole("owner")` → `code: "INSUFFICIENT_ROLE"` + `reasonCode: "OWNER_REQUIRED"`; test identical `reasonCode` in `ar`/`en` while messages localize.
  - `Q6 + N6-A`: Strict `quotaBytes` on `POST`/`PATCH`/`PUT`, duplicate `mailboxId` rejection in `PUT`, `.strict()` on all 7 identified schemas, remove silent fallbacks in `drive-limits.schemas.ts` & `pool.schemas.ts` (`422`), `DELETE` `204`, non-breaking `hasOverride`, effective limit vs override documented, `limitBytes: null` preserved, fix raw English reasons in `drive-limits.controller.ts` & `support.controller.ts`.
  - `Q7 + N9`: Platform seed (`prisma/seed/platform.seed.ts`), Starter scope only (4 topics × 2 locales = 8 production-safe KB articles + 1 welcome announcement `audience: "all"`, `endsAt: null`, `update: {}`).
  - `Q8 + N8`: Option 8A reconciled — zero Stalwart/SMTP/`nodemailer`, zero SFU/TURN, zero MessagingApp, zero Kashier `chargeSavedCard`, zero Stage 4 E2E in this PR.
- **Rejected Proposals:** Implicit phone-only linking; login `twofa_challenge_token` reuse; adding `users.max`; creating an OpenAPI file; `nodemailer`/SMTP/Stalwart HTTP API in this PR; hardcoding an invented `mailQuotaGb` business cap.
- **Remaining Open Micro-Rules (`IMPLEMENTATION_PLAN.md` §3.2):**
  - `O1` (**Decision Required**): 4 group lifecycle confirmations — (a) self-unlink allowed (`O1-2A` recommended), (b) unlink leaves unlinked user's sessions intact (`O1-3A` recommended), (c) dissolve `<= 1` singleton group atomically (`O1-4A` recommended), (d) keep dormant link row on soft-delete & cascade-remove on hard purge (`O1-5A` recommended).
  - `O2` (**Blocker / Decision Required**): Zero existing `platform_settings` key defines max `mailQuotaGb` — confirm technical MySQL 32-bit `INT` cap (`2_147_483_647`) alongside `storage_pools.total_bytes` (`O2-A` recommended) vs adding a new `mail.max_mailbox_quota_gb` platform setting (`O2-B`).
  - `O3` (**Clarification**): Confirm exact proposed Starter KB titles/topics (8 articles) & welcome announcement copy in §3.2 (`O3`).
  - `O4` (**External Confirmation**): Confirm no external/mobile client outside this repo depends on `POST /support/tickets` `data.id`.
  - **Free Context Note:** Confirm leaving `sumPendingInvitationQuotaBytesInTx` (storage pool bytes reservation on expired invites) and `enableMailbox`/`restoreMailbox` untouched unless you want them expanded.

## 6. Approvals and Restrictions
- **Approved:** Stage 1 documentation updates (`IMPLEMENTATION_PLAN.md` and `HANDOFF.md`) ONLY.
- **Unauthorized (Hard Stop):** Starting Stage 2; creating/switching/committing/pushing branches; modifying source code, tests, Prisma schemas, migrations, seeds, or Postman; running Prisma/DB/Redis/Docker/seed commands.

## 7. Git State
- **Current branch:** `feat/review-day3-billing-catalog`
- **HEAD commit:** `4ed5328` (1 commit ahead of `origin/main` @ `be25471`)
- **Working-tree status:** Clean (zero tracked changes; `AGENT/` is gitignored).
- **Commit/push status:** Not committed, not pushed.

## 8. Verification Results
- **Executed:** Read-only source inspection and `git status` verification only.
- **Not Executed:** No build, lint, test, Prisma, DB, Redis, or Docker commands executed.

## 9. Blockers and Risks
- **`O2` (Blocker on N6.4):** No existing `platform_settings` key defines a max `mailQuotaGb`; must confirm `O2-A` (DB 32-bit `INT` technical bound + existing `storage_pools.total_bytes` ceiling) vs `O2-B` (new platform setting) rather than inventing a hardcoded cap.
- **`O1` (Group Lifecycle Rules):** Singleton-group dissolution (`O1-4A`) is critical to prevent `409 ACCOUNT_ALREADY_LINKED` lockouts after unlinking a 2-member group.
- **`Q1.1` Migration Gate:** Requires separately approved Pre-PR Verification Gate (`prisma migrate deploy` + `prisma generate`) before live testing/release.
- **Deferred External Work (`Q8`/`N8`):** Stalwart email/MTA, Egypt SFU/TURN, MessagingApp, and Kashier `chargeSavedCard` remain outside this PR.

## 10. Next Permitted Action
- Wait for user confirmation of `O1–O4`, explicit Stage 1 approval, and exact feature branch name.
- **Requires explicit user approval:** Yes (do not advance to Stage 2 without it).

## 11. Evidence and References
- Plan: `AGENT/features/workspace-hardening-and-staging-integrations/IMPLEMENTATION_PLAN.md` (Revision 3)
- Verified files: `src/core/logger/logger.ts`, `src/modules/platform/settings/setting.schemas.ts`, `src/modules/mail/mailboxes/mailbox.invitation.ts`, `src/modules/identity/invitations/invitation.{service,repository,schemas}.ts`, `src/modules/mail/mailboxes/mailbox.{schemas,service}.ts`, `src/modules/domains/domains/domain.service.ts`, `src/modules/domains/dns-checks/dns-check.service.ts`, `src/modules/platform/support/support.{service,repository,controller}.ts`, `src/modules/storage/pools/{drive-limits,pool}.*.ts`, `src/core/http/error-handler.ts`, `src/core/auth/require-role.ts`, `prisma/seed/platform.seed.test.ts`.

## 12. Handoff Notes
- Stage 2 has NOT started. Do not modify code/schemas/seeds/Postman or switch branches until explicit Stage 1 approval and an exact branch name are given.
- When creating the feature branch after approval, branch strictly from freshly fetched `origin/main` (NOT `feat/review-day3-billing-catalog`).

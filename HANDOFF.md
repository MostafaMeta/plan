# Task Handoff — Workspace Hardening, Contract Alignment & Staging Integrations

**Last Updated:** 2026-12-28 13:58:00 +02:00
**Current Status:** Awaiting Approval
**Current Workflow:** Stage 1
**Last Updated By:** Current task agent

## 1. Task Objective
- Remediate Workspace live-testing findings (`W1–W8`, `W12` / Audit §9) strictly bounded by finalized user decisions `Q1–Q8`, `N1–N9`, and `O1–O4`.
- Authoritative plan: `AGENT/features/workspace-hardening-and-staging-integrations/IMPLEMENTATION_PLAN.md` (Revision 4).
- Relevant references: BRD v1.8 (`BR-01`, `BR-03`, `BR-12`, `BR-13`, `BR-21`, `BR-26`, §6.1, §7, §15, §16, §25, §26, §28, §34, `FR-VWR-05`), Auth Proposal v4, Schema Lessons, `prisma/README.md`, and `AGENT/project-context/*`.

## 2. Current State
- Stage 1 Revision 4 is **complete**: all `Q1–Q8`, `N1–N9`, and `O1–O4` decisions are locked in `IMPLEMENTATION_PLAN.md`, the full O2 storage-pool ceiling & reservation trace across all 10 mail quota/allocation paths is complete, and the full 8-point Revision 4 consistency & security review (`R4-1`–`R4-8`) is documented.
- Last completed step: Updated `IMPLEMENTATION_PLAN.md` (Revision 4) and synchronized this `HANDOFF.md`.
- Current approval boundary: **Stage 1 Hard Stop** — awaiting confirmation on the 4 remaining focused questions surfaced by the Revision 4 audit (`R4-1`, `R4-2`, `R4-4`, `R4-6` + Free Plan linking check), explicit Stage 1 approval, and the exact feature branch name. **Stage 2 has NOT started.**

## 3. Completed Work
- Incorporated all final approvals `O1` (`O1-2A`, `O1-3A`, `O1-4A`, `O1-5A`), `O2-A`, `O3`, and `O4` into `IMPLEMENTATION_PLAN.md` (Revision 4) — none left unresolved.
- Executed full source-code investigation for O2 storage-pool ceiling & reservation paths:
  - `src/modules/mail/mailboxes/mailbox.invitation.ts` (all 310 lines): verified `sumPendingInvitationQuotaBytesInTx` (L31–38) has NO `expiresAt > now` filter (expired invitations freeze storage bytes indefinitely); verified `validateInvitationMailQuotaInTx` (L92) and `provisionOrUpdateInvitedMailboxInTx` (L164) call `storage.get` outside `tx`.
  - `src/modules/mail/mailboxes/mailbox.service.ts` (L559–1870) & `mailbox.repository.ts` (L311–331): traced all 10 allocation/reservation paths; confirmed `ensureOwnerFirstMailbox` (L1863–1868) omits `sumPendingInvitationQuotaBytesInTx`; confirmed `enableMailbox`/`restoreMailbox` are storage-safe because `sumAllocatedQuotaBytes` includes `active`+`disabled`+`deleted` (`BR-13`).
  - `src/modules/storage/pools/pool.service.ts` (L146–279): confirmed `poolService.get(tenantId, kind)` reads from top-level `db` outside `tx` (`R4-3`) and verified Personal Free (`1 GiB`) vs Workspace Trial (`2 GiB`) pool rules.
  - `src/modules/identity/tenants/tenant-final-purge.repository.ts` (L155–210) & `src/apps/wire-retention-deps.ts`: confirmed 5-year final purge deletes `users` where `ON DELETE CASCADE` alone would leave orphaned singleton `account_link_groups` (`R4-5`).
- Zero edits outside `IMPLEMENTATION_PLAN.md` and `HANDOFF.md`.

## 4. Remaining Work
- Confirm the 4 focused questions from the Revision 4 review (`R4-1`, `R4-2`, `R4-4`, `R4-6` + Free Plan Personal-link confirmation) and obtain explicit Stage 1 approval + exact feature branch name.
- Pre-implementation Git workflow (`git fetch origin main` + `git checkout -b <branch> origin/main`).
- Stage 2 implementation, offline checks, Postman update, `IMPLEMENTATION_REPORT.md`, `AGENT/PR/workspace-hardening-and-staging-integrations.md`, `AGENT/api/testing/`, and `AGENT/project-context/` updates.
- Separately approved **Pre-PR Verification Gate** (`prisma migrate deploy`, `prisma generate`, `npm run db:seed`, real DB/Redis tests).
- Separately approved **Stage 4** live HTTP E2E (if requested) and **Stage 3** Git commit & push.

## 5. Decisions and Questions
- **Confirmed User Decisions (Final — `Q1–Q8`, `N1–N9`, `O1–O4`):**
  - `Q1 + N1-A + N2-A + O1`: Group tables (`account_link_groups` + `account_link_members`, `UNIQUE(user_id)`, company accounts only, Viewers excluded); `POST /me/accounts/link` (credentials + target 2FA, `409 ACCOUNT_ALREADY_LINKED`); `DELETE /me/accounts/:userId/link` (self-unlink `O1-2A`, preserve active sessions with immediate cross-account switch termination `O1-3A`, atomic `<= 1` singleton dissolution `O1-4A`, soft-deleted dormant/hidden & cascade-purged `O1-5A`); `POST /auth/switch-account` (`{ userId, totpCode? }`, target secret, nested redaction, old session preserved on error, atomic session replacement + cookie rotation + dual-tenant audit, `{ role, product, companyKind, redirectTo }`).
  - `Q2 + N3-B`: Unified seat count (`active` + unexpired `invited` `expiresAt > now`) under `mailboxes.max` (no `users.max`); `409` on `deleted`/`invited` → `active`; guard expired-invite `resendInvitation` (`L0`), `POST /mail/mailboxes` (`L0 → L1 → L2`), and `acceptInvitation` (`L0`); `403 PLAN_USER_LIMIT_REACHED { key: "mailboxes.max", limit, current, invited }`.
  - `Q3 + N4-A`: Worker-driven DNS; claim redaction on all `verifyDomain` paths; `200` retry queued/not-queued, `409 DOMAIN_VERIFICATION_PENDING`, `409 DNS_RECORDS_MISSING` (all authorized records, only after actual worker check), `409 DOMAIN_ALREADY_ACTIVE`.
  - `Q4 + N5-A + O4`: Lockstep `201 { success: true, data: { ticket, messages: [initialMessage] } }`, Postman & contract tests updated, no compatibility header, no OpenAPI file.
  - `Q5 + N7-A`: Preserve AuthZ rules; exempt `"reasonCode"` from `errorHandler` translation; `requireRole("owner")` → `code: "INSUFFICIENT_ROLE"` + `reasonCode: "OWNER_REQUIRED"`; dual-locale `ar`/`en` stability tests.
  - `Q6 + N6-A + O2-A`: Strict `quotaBytes` (`POST`/`PATCH`/`PUT`), duplicate `mailboxId` rejection in `PUT`, `.strict()` on all 7 schemas, remove silent query fallbacks (`drive-limits.schemas.ts`, `pool.schemas.ts` → `422`), `DELETE` `204`, non-breaking `hasOverride`, effective limit vs override documented, `limitBytes: null` preserved, `mailQuotaGb <= 2_147_483_647` (no new platform setting, `storage_pools.total_bytes` authoritative ceiling), fix raw English reasons in `drive-limits.controller.ts` & `support.controller.ts`.
  - `Q7 + N9 + O3`: Exact approved Starter content in `prisma/seed/platform.seed.ts` (8 KB articles + 1 welcome announcement, `update: {}`, `endsAt: null`, no expansion).
  - `Q8 + N8`: Option 8A reconciled — zero Stalwart/SMTP/`nodemailer`, SFU/TURN, MessagingApp, Kashier `chargeSavedCard`, or Stage 4 E2E in this PR.
- **Focused Items Requiring Confirmation From Revision 4 Audit (`IMPLEMENTATION_PLAN.md` §3.2 & Free Context):**
  1. `R4-1` (**Confirmed defect**): Confirm excluding expired invitations (`expiresAt > now`) from `sumPendingInvitationQuotaBytesInTx` **coupled with** re-running `validateInvitationMailQuotaInTx` inside expired-invite `resendInvitation` (under `L0 → L2`).
  2. `R4-2` (**Confirmed defect**): Confirm adding `pendingInviteBytes` (`sumPendingInvitationQuotaBytesInTx`) to `ensureOwnerFirstMailbox` (`mailbox.service.ts:1863-1868`).
  3. `R4-4` (**Missing business decision / contradiction**): Confirm making `DELETE /api/v1/me/accounts/:userId/link` strictly self-only (`params.userId === ctx.actor.userId`, else `403 SELF_UNLINK_ONLY`) per `O1-2A`.
  4. `R4-6` (**Missing business decision**): Confirm rejecting `POST /api/v1/me/accounts/link` with `409 ACCOUNT_ALREADY_LINKED` whenever the target account already belongs to *any* group (even if caller has no group), plus confirming Personal Free accounts are eligible to join `account_link_groups` (consistent with `Q1.3`).

## 6. Approvals and Restrictions
- **Approved:** Stage 1 Revision 4 documentation updates (`IMPLEMENTATION_PLAN.md` and `HANDOFF.md`) ONLY.
- **Unauthorized (Hard Stop):** Starting Stage 2; creating/switching/committing/pushing branches; modifying application code, tests, Prisma schemas, migrations, seeds, or Postman; running Prisma/DB/Redis/Docker/seed commands.

## 7. Git State
- **Current branch:** `feat/review-day3-billing-catalog`
- **HEAD commit:** `4ed5328` (1 commit ahead of `origin/main` @ `be25471`)
- **Working-tree status:** Clean (zero tracked changes; `AGENT/` is gitignored).
- **Commit/push status:** Not committed, not pushed.

## 8. Verification Results
- **Executed:** Read-only source inspection and `git status` verification only.
- **Not Executed:** Zero build, lint, test, Prisma, DB, Redis, or Docker commands executed.

## 9. Blockers and Risks
- **`R4-1` & `R4-2` (Storage Ceiling Defects):** Expired invitations currently freeze Mail pool bytes indefinitely (`mailbox.invitation.ts:31-38`), and `ensureOwnerFirstMailbox` omits pending invite reservations (`mailbox.service.ts:1868`).
- **`R4-3` (Concurrency Defect — Planned Fix Included):** `poolService.get()` reads `storage_pools` outside `tx` across all 7 locked Mail quota callers; planned fix adds optional `tx`.
- **`R4-5` (Purge Defect — Planned Fix Included):** 5-year Tenant Final Purge (`tenant-final-purge.repository.ts`) must dissolve resulting `<= 1` singleton `account_link_groups` explicitly before `DELETE FROM users`.
- **`Q1.1` Migration Gate:** Requires separately approved Pre-PR Verification Gate (`prisma migrate deploy` + `prisma generate`) before live testing/release.
- **Deferred External Work (`Q8`/`N8`):** Stalwart email/MTA, Egypt SFU/TURN, MessagingApp, and Kashier `chargeSavedCard` remain outside this PR.

## 10. Next Permitted Action
- Wait for user confirmation on `R4-1`, `R4-2`, `R4-4`, `R4-6` (+ Free Plan Personal-link note), explicit Stage 1 approval, and exact feature branch name.
- **Requires explicit user approval:** Yes (do not advance to Stage 2 without it).

## 11. Evidence and References
- Plan: `AGENT/features/workspace-hardening-and-staging-integrations/IMPLEMENTATION_PLAN.md` (Revision 4)
- Newly audited files in Revision 4:
  - `src/modules/mail/mailboxes/mailbox.invitation.ts` (L1–310)
  - `src/modules/mail/mailboxes/mailbox.service.ts` (L559–1870)
  - `src/modules/mail/mailboxes/mailbox.repository.ts` (L311–331)
  - `src/modules/storage/pools/pool.service.ts` (L1–451)
  - `src/modules/identity/tenants/tenant-final-purge.repository.ts` (L155–210)
  - `src/apps/wire-retention-deps.ts` (L1–506)

## 12. Handoff Notes
- Stage 2 has NOT started. Do not touch code/schemas/migrations/seeds/Postman or switch branches until explicit Stage 1 approval and an exact feature branch name are provided.
- Branch strictly from freshly fetched `origin/main` when Stage 2 is authorized.

# Task Handoff — Workspace Hardening, Contract Alignment & Staging Integrations

**Last Updated:** 2026-12-28 14:35:00 +02:00
**Current Status:** Awaiting Approval
**Current Workflow:** Stage 1
**Last Updated By:** Current task agent

## 1. Task Objective
- Remediate Workspace live-testing findings (`W1–W8`, `W12` / Audit §9) strictly bounded by finalized user decisions `Q1–Q8`, `N1–N9`, `O1–O4`, `R4-1`–`R4-8`, and `OQ-FP1 (Option A)`.
- Authoritative plan: `AGENT/features/workspace-hardening-and-staging-integrations/IMPLEMENTATION_PLAN.md` (Revision 6).
- Relevant references: BRD v1.8 (`BR-01`, `BR-03`, `BR-12`, `BR-13`, `BR-21`, `BR-26`, §6.1, §7, §15, §16, §25, §26, §28, §34, `FR-VWR-05`), Auth Proposal v4, Schema Lessons, `prisma/README.md`, and `AGENT/project-context/*`.

## 2. Current State
- Stage 1 **Revision 6** is **complete**: `OQ-FP1` is closed as **DECIDED — Option A**, zero unresolved business questions remain, and all technical review items (`R4-7` trusted-proxy/IPv4-IPv6 normalization/shared-IP/atomic Lua/`Retry-After`, `R4-1`/`R4-2`/`R4-3` end-to-end lock-chain & nested-callee audit, and `R4-5` multi-tenant final-purge atomicity) have been verified directly against source code and incorporated.
- Last completed step: Updated `IMPLEMENTATION_PLAN.md` to Revision 6 and synchronized this `HANDOFF.md`.
- Current approval boundary: **Stage 1 Hard Stop** — awaiting review of Revision 6, **explicit Stage 1 approval**, and the **exact feature branch name**. **Stage 2 has NOT started.**

## 3. Completed Work
- Closed `OQ-FP1` as **DECIDED — Option A** across `IMPLEMENTATION_PLAN.md` (header, §1.1, §1.2, §3.1, §3.2, §5, §8, §9.1, §10, §12.1, §13, §14, and Free Context Notes), explicitly recording it as an approved user business decision with strict non-merging tenant/data/permission/quota/plan/entitlement boundaries across Personal Free, Personal Paid, Workspace Trial, and Business Workspace Paid.
- Completed read-only technical verification for Revision 6 across:
  - `src/core/http/create-app.ts` (L52–58, L100–104): confirmed Express `trust proxy` configuration (`parseTrustProxy(env.TRUST_PROXY)`).
  - `src/core/http/error-handler.ts` (L85–106): confirmed `errorHandler` already sets HTTP `Retry-After` from `err.details.retryAfterSeconds` on `429` `AppError`.
  - `src/core/http/rate-limit.ts` (L1–265): finalized single-round-trip dual-key atomic Lua `EVAL` design (`recordFailure` + `assertAllowed`), `normalizeClientIp`, shared-IP behavior, asymmetric reset, and fail-closed `503 RATE_LIMITER_UNAVAILABLE`.
  - `src/modules/identity/invitations/invitation.{service,repository}.ts`, `src/modules/identity/identity.public.ts`, `src/modules/mail/mailboxes/{mailbox.invitation,mailbox.service,mailbox.import.service}.ts`, `src/modules/billing/entitlements/entitlement.service.ts`: verified complete end-to-end lock chains across all callers and nested functions (`L0 → L1 → L2 → L4 → L5`, zero higher-to-lower lock inversions) and aligned CSV import preview `remainingUserSeats`.
  - `src/apps/wire-retention-deps.ts` (L358–454) & `src/modules/identity/tenants/tenant-final-purge.repository.ts` (L155–217): verified `runFinalDeletedAccountPurge` single-transaction wrapper and documented atomic `0`/`1`-member dissolution vs `>= 2`-member preservation across multi-tenant groups.
- Verified zero edits outside `IMPLEMENTATION_PLAN.md` and `HANDOFF.md`.

## 4. Remaining Work
- User review of Revision 6, **explicit Stage 1 approval**, and **exact feature branch name**.
- Pre-implementation Git workflow (`git fetch origin main` + `git checkout -b <branch> origin/main`).
- Stage 2 implementation, offline checks (`prisma validate`, `check:circular`, `typecheck`, `lint`, `build`, Jest suites), Postman update (validated JSON), `IMPLEMENTATION_REPORT.md`, `AGENT/PR/workspace-hardening-and-staging-integrations.md`, `AGENT/api/testing/`, and `AGENT/project-context/` updates.
- Separately approved **Pre-PR Verification Gate** (`prisma migrate deploy`, `prisma generate`, `npm run db:seed`, real MySQL/Redis integration tests).
- Separately approved **Stage 4** live HTTP E2E (if requested) and **Stage 3** Git commit & push.

## 5. Decisions and Questions
- **Confirmed User Decisions (Final — `Q1–Q8`, `N1–N9`, `O1–O4`, `R4-1`–`R4-8`, `OQ-FP1 Option A`):**
  - `Q1 + N1-A + N2-A + O1 + R4-4..R4-7 + OQ-FP1 Option A`: Group tables (`account_link_groups` + `account_link_members`, `UNIQUE(user_id)`). **Explicit user decision (`OQ-FP1 Option A`):** Personal Free (`account_type = 'company'`, `tenant_kind = 'personal'`, no paid subscription) IS eligible for Account Linking with Business Workspace accounts alongside Personal Paid, Workspace Trial, and Business Workspace Paid, subject to all existing security/2FA/eligibility rules; Viewers and `!FORCED_RESET!` remain excluded; Account Linking enables switching **only** and NEVER merges or transfers tenants, users, mailboxes, data, permissions, quotas, plans, subscriptions, or entitlements. Strict self-only unlink (`403 SELF_UNLINK_ONLY` leaking nothing, preserves sessions while immediately revoking switch, dissolves `<= 1` singleton group), atomic multi-tenant cleanup in `purgeTenantIdentityRowsInTx` (`0`/`1` dissolved, `>= 2` preserved), inline target-secret TOTP with atomic Lua dual-bucket limiter (`5/15m` pair + `10/15m` hashed normalized IP+target, `Retry-After`, asymmetric reset, fail-closed `503 RATE_LIMITER_UNAVAILABLE`).
  - `Q2 + N3-B + O2-A + R4-1..R4-3`: Unified seat count (`active` + unexpired `invited` `expiresAt > now`) under `mailboxes.max` (no `users.max`); `409` on `deleted`/`invited` → `active`; coupled `R4-1` fix (`expiresAt > now` in `sumPendingInvitationQuotaBytesInTx` + `L0 → L2` mail-quota & seat revalidation on expired-invite `resendInvitation` with in-TX invitation re-read); `POST /mail/mailboxes` (`L0 → L1 → L2` + unified seats + CSV preview alignment); `acceptInvitation` (`L0` + `activeUsers < mailboxes.max`); `ensureOwnerFirstMailbox` includes `sumPendingInvitationQuotaBytesInTx` (`R4-2`); `poolService.get(tenantId, kind, tx)` reads inside active TX across all 7 locked Mail quota callers (`R4-3`); `mailQuotaGb <= 2_147_483_647`; `403 PLAN_USER_LIMIT_REACHED { key: "mailboxes.max", limit, current, invited }`.
  - `Q3 + N4-A`: Worker-driven DNS; claim redaction on all `verifyDomain` paths; `200` retry queued/not-queued, `409 DOMAIN_VERIFICATION_PENDING`, `409 DNS_RECORDS_MISSING` (all authorized records, only after actual worker check), `409 DOMAIN_ALREADY_ACTIVE`.
  - `Q4 + N5-A + O4`: Lockstep `201 { success: true, data: { ticket, messages: [initialMessage] } }`, Postman & contract tests updated, no compatibility header, no OpenAPI file.
  - `Q5 + N7-A`: Preserve AuthZ rules; exempt `"reasonCode"` from `errorHandler` translation; `requireRole("owner")` → `code: "INSUFFICIENT_ROLE"` + `reasonCode: "OWNER_REQUIRED"`; dual-locale `ar`/`en` stability tests.
  - `Q6 + N6-A`: Strict `quotaBytes` (`POST`/`PATCH`/`PUT`), duplicate `mailboxId` rejection in `PUT`, `.strict()` on all 7 schemas, remove silent query fallbacks (`drive-limits.schemas.ts`, `pool.schemas.ts` → `422`), `DELETE` `204`, non-breaking `hasOverride`, effective limit vs override documented, `limitBytes: null` preserved, fix raw English reasons in `drive-limits.controller.ts` & `support.controller.ts`.
  - `Q7 + N9 + O3`: Exact approved Starter content in `prisma/seed/platform.seed.ts` (8 KB articles + 1 welcome announcement, `update: {}`, `endsAt: null`, no expansion).
  - `Q8 + N8 + R4-8`: Option 8A reconciled (zero Stalwart/SMTP/`nodemailer`, SFU/TURN, MessagingApp, Kashier `chargeSavedCard`, or Stage 4 E2E in this PR) + full Postman & strict-assertion test synchronization.
- **Unresolved Business Questions:** **None (`0`).**

## 6. Approvals and Restrictions
- **Approved:** Stage 1 Revision 6 documentation updates (`IMPLEMENTATION_PLAN.md` and `HANDOFF.md`) ONLY.
- **Unauthorized (Hard Stop):** Starting Stage 2; creating/switching/committing/pushing branches; modifying application code, tests, Prisma schemas, migrations, seeds, or Postman; running Prisma/DB/Redis/Docker/seed commands.

## 7. Git State
- **Current branch:** `feat/review-day3-billing-catalog`
- **HEAD commit:** `4ed5328` (1 commit ahead of `origin/main` @ `be25471`)
- **Working-tree status:** Clean (zero tracked changes; `AGENT/` is gitignored).
- **Commit/push status:** Not committed, not pushed.

## 8. Verification Results
- **Executed:** Read-only source inspection (`create-app.ts`, `error-handler.ts`, `rate-limit.ts`, `invitation.{service,repository}.ts`, `identity.public.ts`, `mailbox.{invitation,service,import.service}.ts`, `entitlement.service.ts`, `wire-retention-deps.ts`, `tenant-final-purge.repository.ts`) and `git status` verification only.
- **Not Executed:** Zero build, lint, test, Prisma, DB, Redis, or Docker commands executed.

## 9. Blockers and Risks
- **Business Blockers:** None (`0` unresolved business questions).
- **Technical / Operational Dependencies:**
  - **`Q1.1` Migration Gate:** Requires separately approved Pre-PR Verification Gate (`prisma migrate deploy` + `prisma generate` + `db:seed` + real DB/Redis tests) before live testing/release.
  - **Lockstep Frontend Release (`N5-A`, `O4`):** Coordinated FE deployment for `POST /support/tickets`, strict `quotaBytes`/query validation, and 4-state `verifyDomain`.
  - **Shared-IP NAT Trade-Off (`R4-7` Bucket 2):** Documented in §9.3(4) — `10/15m` IP+target spray limit blocks that same target from that same shared IP for up to 15 min without affecting other targets or other IPs.
  - **Deferred External Work (`Q8`/`N8`):** Stalwart email/MTA, Egypt SFU/TURN, MessagingApp, Kashier `chargeSavedCard`, and Stage 4 live Staging E2E remain outside this PR.

## 10. Next Permitted Action
- Wait for user review of Revision 6, **explicit Stage 1 approval**, and the **exact feature branch name**.
- **Requires explicit user approval:** Yes (do not advance to Stage 2 without it).

## 11. Evidence and References
- Plan: `AGENT/features/workspace-hardening-and-staging-integrations/IMPLEMENTATION_PLAN.md` (Revision 6)
- Newly verified files in Revision 6: `src/core/http/create-app.ts`, `src/core/http/error-handler.ts`, `src/core/http/rate-limit.ts`, `src/modules/identity/invitations/invitation.{service,repository}.ts`, `src/modules/identity/identity.public.ts`, `src/modules/mail/mailboxes/{mailbox.invitation,mailbox.service,mailbox.import.service}.ts`, `src/modules/billing/entitlements/entitlement.service.ts`, `src/apps/wire-retention-deps.ts`, `src/modules/identity/tenants/tenant-final-purge.repository.ts`.

## 12. Handoff Notes
- Stage 2 has NOT started. Do not touch source code, tests, schemas, migrations, seeds, Postman, or Git branches until explicit Stage 1 approval and an exact branch name are provided.
- Branch strictly from freshly fetched `origin/main` when Stage 2 is authorized.

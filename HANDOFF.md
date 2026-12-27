# Task Handoff — Workspace Hardening, Contract Alignment & Staging Integrations

**Last Updated:** 2026-12-27 16:38:00 +02:00
**Current Status:** Awaiting Approval
**Current Workflow:** Stage 1
**Last Updated By:** Current task agent

## 1. Task Objective
- Remediate Workspace live-testing findings (`W1–W8`, `W12` / Audit §9) bounded strictly by confirmed user decisions `Q1–Q8`.
- Authoritative plan: `AGENT/features/workspace-hardening-and-staging-integrations/IMPLEMENTATION_PLAN.md` (Revision 2).
- Relevant references: BRD v1.8 (`BR-01`, `BR-03`, `BR-12`, `BR-21`, `BR-26`, §6.1, §7, §15, §16, §25, §26, §34, `FR-VWR-05`), Auth Proposal v4, Schema Lessons, `prisma/README.md`, and `AGENT/project-context/*`.

## 2. Current State
- Stage 1 Revision 2 is **complete**: all user decisions on `Q1–Q8` are recorded verbatim in `IMPLEMENTATION_PLAN.md`, and a fresh end-to-end codebase review across all 12 requested dimensions has been executed.
- Last completed step: Updated `IMPLEMENTATION_PLAN.md` (Revision 2) and this `HANDOFF.md` with fresh audit findings and newly surfaced blockers/decisions (`N1–N9`).
- Current approval boundary: **Stage 1 Hard Stop** — awaiting user decisions on `N1–N7` & `N9`, explicit Stage 1 approval, and the exact feature branch name. **Stage 2 has NOT started.**

## 3. Completed Work
- Recorded final user decisions `Q1–Q8` verbatim in `IMPLEMENTATION_PLAN.md` §3.1 and reconciled §1–§14 (including removing `nodemailer`/SMTP from scope per `Q8`, adding explicit account-linking migration scope per `Q1.1`, and aligning AC #4 with `Q8`).
- Performed fresh source-code inspection across:
  - `src/modules/platform/support/{support.service,support.repository,support.controller}.ts` (verified `create()` ALWAYS creates 1 initial `CustomerTicketMessageRow` `{ id, body, createdAt }`)
  - `src/modules/domains/{domains/domain.service,dns-checks/dns-check.service}.ts` (found `lastCheckedAt: null` / `checkedAt: null` initial default `"missing"` state and existing claim-redaction leak at `domain.service.ts:661`)
  - `src/modules/identity/invitations/{invitation.service,invitation.schemas}.ts` (found expired-invite `resendInvitation` seat-limit bypass at lines 697–739)
  - `src/modules/mail/mailboxes/{mailbox.schemas,mailbox.service}.ts` (found duplicate `mailboxId` arithmetic bug in `bulkUpdateQuotas` lines 1285–1322, missing `.strict()`, and `mailbox.service.ts:622` mailbox-only seat count)
  - `src/modules/storage/pools/{drive-limits.schemas,drive-limits.service,drive-limits.controller,drive-limits.routes,pool.schemas,pool.routes}.ts` (found shared silent `pageLimit` fallback on `largest-files`, silent `days` fallback in `pool.schemas.ts`, and raw English `reason` at `drive-limits.controller.ts:14`)
  - `src/modules/identity/{tenants/ownership-transfer.service,auth/auth.service}.ts` and `prisma/seed/{platform.seed.test,seed.test}.ts`
- Zero edits outside `IMPLEMENTATION_PLAN.md` and `HANDOFF.md`.

## 4. Remaining Work
- Resolve newly surfaced items `N1–N7` and `N9` with the user and update `IMPLEMENTATION_PLAN.md` if needed.
- Obtain explicit Stage 1 approval + exact feature branch name.
- Pre-implementation Git workflow (`git fetch origin main` + `git checkout -b <branch> origin/main`).
- Stage 2 implementation, offline checks, Postman update, `IMPLEMENTATION_REPORT.md`, `AGENT/PR/workspace-hardening-and-staging-integrations.md`, and `AGENT/project-context/` updates.
- Separately approved **Pre-PR Verification Gate** (`prisma migrate deploy` for `Q1.1` explicit linking table, `prisma generate`, `npm run db:seed` for Starter content, real DB/Redis tests).
- Separately approved **Stage 4** live HTTP E2E (if requested) and **Stage 3** Git publish.

## 5. Decisions and Questions
- **Confirmed User Decisions (Final — Q1–Q8):**
  - `Q1.1`: New explicit account-linking table + migration (NOT implicit phone linking).
  - `Q1.2`: Option 1A (enforce 2FA/`!FORCED_RESET!` parity; exclude `deleted`/`disabled`/`invited` users & `deleted`/`blocked` tenants; allow `pre_domain`).
  - `Q1.3`: Proposed `{ role, product, companyKind, redirectTo }` mapping (`"/personal"`, `"/onboarding/domain"`, `"/send"`, `"/workspace"`).
  - `Q1.4`: Atomic old-session revocation, sorted `L5` lock, device reuse without SMS OTP, fresh HttpOnly cookies, dual-tenant `auth.account_switched` audit.
  - `Q2`: Option 2A (exclude expired invites, reject `deleted → active` & `invited → active` with `409`, keep `mailboxes.max`, no `users.max`).
  - `Q3`: Option 3A (worker-driven DNS; honest distinction between retry queued vs pending/unchecked vs checked missing/wrong; strict claim redaction).
  - `Q4`: Option 4A (`201 { success: true, data: { ticket, messages } }`, code-verified 1 initial message; update Postman + contract tests; NO OpenAPI file).
  - `Q5`: Proposed `reasonCode` parity; preserve existing AuthZ rules; test identical `reasonCode` in `ar` and `en` while messages localize.
  - `Q6`: Strict quota validation across `POST`/`PATCH`/`PUT` mailbox endpoints; consistent strict validation on `drive-limits`, `DELETE` `204`, non-breaking `hasOverride`, invalid queries `422`, document effective limit vs override, preserve `limitBytes: null`.
  - `Q7`: Platform seed (`prisma/seed/platform.seed.ts`), Starter scope ONLY.
  - `Q8`: Option 8A with Stalwart deferred outside this PR (NO `nodemailer`, NO SMTP adapter, NO Stalwart HTTP API).
- **Rejected Proposals:** `nodemailer` / SMTP adapter / Stalwart HTTP API in this PR; creating an OpenAPI file; adding `users.max`; implicit phone-only account linking.
- **Newly Surfaced Pending Items (`IMPLEMENTATION_PLAN.md` §3.3):**
  - `N1` (**Blocker / Decision Required**): Exact schema (`account_link_groups` + `account_link_members` vs pairwise) & authenticated link/unlink endpoints for Q1.1.
  - `N2` (**Decision Required**): Exact 2FA step on `POST /auth/switch-account` (inline optional `totpCode` preserving old session on failure vs extending `twofa_challenge_token`).
  - `N3` (**Blocker / Security Vulnerability**): Close expired-invite `resendInvitation` seat-limit bypass (`invitation.service.ts:697-739`); optionally align `POST /mail/mailboxes` seat count.
  - `N4` (**Decision Required**): 4-state `POST /domains/:id/verify` contract (`200` retry queued, `409 DOMAIN_VERIFICATION_PENDING` when unchecked, `409 DNS_RECORDS_MISSING` only when checked, `409` already verified) + full vs non-`ok` `records` array.
  - `N5` (**Clarification**): Lockstep FE release vs temporary compatibility window for `POST /support/tickets`.
  - `N6` (**Decision Required**): Include duplicate `mailboxId` guard in `PUT /mail/mailboxes/quotas`, `pool.schemas.ts` `days` strictness, `invitation.schemas.ts` `mailQuotaGb` max cap, and `drive-limits.controller.ts` `TENANT_REQUIRED` localization.
  - `N7` (**Clarification**): `reasonCode: "OWNER_REQUIRED"` vs `"INSUFFICIENT_ROLE"` on `requireRole("owner")` middleware.
  - `N8` (**Risk — Reconciled**): Reconciled AC #4 with Q8 Stalwart/SFU deferral.
  - `N9` (**Operational Risk / Clarification**): Confirm exact production-safe Starter seed copy (8 KB articles + 1 welcome announcement in `platform.seed.ts`).

## 6. Approvals and Restrictions
- **Approved:** Stage 1 discovery, recording `Q1–Q8`, fresh review, and updating `IMPLEMENTATION_PLAN.md` + `HANDOFF.md` ONLY.
- **Unauthorized (Hard Stop):** Starting Stage 2; creating/switching/committing/pushing Git branches; editing application code, tests, Prisma schemas, migrations, seeds, or Postman; running DB/Redis/Docker/`prisma generate`/`prisma migrate`/`db:seed`.

## 7. Git State
- **Current branch:** `feat/review-day3-billing-catalog`
- **HEAD commit:** `4ed5328` (1 commit ahead of `origin/main` @ `be25471`)
- **Working-tree status:** Clean (no tracked modifications; `AGENT/` is gitignored).
- **Commit/push status:** Not committed, not pushed.

## 8. Verification Results
- **Executed:** Read-only source inspection and `git status` verification only.
- **Not Executed:** No build, lint, test, Prisma, DB, Redis, or Docker commands executed in Stage 1.

## 9. Blockers and Risks
- **`N1` (Blocker):** Explicit account-linking table schema & link creation/verification flow must be confirmed before Stage 2 can implement W2.
- **`N3` (Security Vulnerability):** Without guarding `resendInvitation` on expired invites, Q2 Option 2A creates a direct `mailboxes.max` bypass.
- **`Q1.1` Migration Dependency:** Introducing a new table requires a separately approved Pre-PR Verification Gate (`prisma migrate deploy` + `prisma generate`) before live testing/release.
- **Deferred Production Boot Blockers (Q8):** `MAIL_SERVER_PROVIDER=real` (Stalwart), `MEDIA_SERVER_PROVIDER=real` (Egypt SFU/TURN), `EMAIL_PROVIDER=real` (Stalwart), and `MESSAGING_APP_PROVIDER=real` remain deferred external work items.

## 10. Next Permitted Action
- Wait for user decisions on `N1–N7` and `N9`, explicit Stage 1 approval, and exact feature branch name.
- **Requires explicit user approval:** Yes (do not advance to Stage 2 without it).

## 11. Evidence and References
- Plan: `AGENT/features/workspace-hardening-and-staging-integrations/IMPLEMENTATION_PLAN.md` (Revision 2)
- Freshly audited files:
  - `src/modules/platform/support/support.service.ts` (L97–160) & `support.repository.ts` (L31–35, L154–209)
  - `src/modules/domains/domains/domain.service.ts` (L269–286, L592–662, L707–756) & `dns-checks/dns-check.service.ts` (L335–490)
  - `src/modules/identity/invitations/invitation.service.ts` (L697–739) & `invitation.schemas.ts` (L71–81)
  - `src/modules/mail/mailboxes/mailbox.schemas.ts` (L13–137) & `mailbox.service.ts` (L622–631, L1232, L1259–1335)
  - `src/modules/storage/pools/drive-limits.{schemas,service,controller,routes}.ts` & `pool.{schemas,routes}.ts`
  - `src/modules/identity/tenants/ownership-transfer.service.ts` (L88–155)
  - `prisma/seed/platform.seed.test.ts` (L15–26) & `prisma/seed/seed.test.ts`

## 12. Handoff Notes
- Stage 2 has NOT started. Do not treat the user's Q1–Q8 answers as approval to begin implementation — the user explicitly instructed Stage 1 plan update + fresh review only.
- When Stage 1 is later approved with a feature branch name, create the branch from freshly fetched `origin/main` (not `feat/review-day3-billing-catalog`).

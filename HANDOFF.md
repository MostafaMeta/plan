# Task Handoff — Review Day 4 (Billing Checkout, Payment Webhooks & Invoices / Subscriptions)

**Last Updated:** 2026-12-29 17:40 +02:00
**Current Status:** Awaiting Approval (Stage 1 Plan Rev. 2 Finalized — Ready for Explicit Stage 2 Approval)
**Current Workflow:** Stage 1
**Last Updated By:** Current task agent

## 1. Task Objective
- Audit and verify `src/modules/billing/**` (checkout, quote, coupons, add-ons, wallet, Kashier webhook, refunds, reconciliation, invoices & PDF, subscriptions) and `src/modules/meetings/media-server.webhook.ts` across all **27 Postman requests** in Folders `21 - Billing / Checkout`, `22 - WebHooks`, and `23 - Invoices & Subscriptions` in Arabic (`ar`) and English (`en`), implementing confirmed Stage 2 fixes (`F-01`, `F-02`, `F-03`, `A-01`) with automated tests and running live local Docker verification + Postman sync + PDF report in separately approved Stage 4.
- Authoritative Plan (Rev. 2): `AGENT/features/review-day4-billing-checkout-webhooks/IMPLEMENTATION_PLAN.md`.

## 2. Current State
- **Stage 1:** Completed read-only context recovery, BRD/Schema/source/Postman audit, semantic verification of `F-03`, authoritative eligibility verification of `Q3 = Option B` (`A-01`), and saved **Rev. 2** of `IMPLEMENTATION_PLAN.md`.
- **Last Completed Step:** Recorded final user decisions `Q1`–`Q3` in `IMPLEMENTATION_PLAN.md` (Rev. 2) and updated `HANDOFF.md`.
- **Approval Boundary:** Stopped strictly at Stage 1 Hard Stop. Zero code, tests, Postman files, Git branches, or DB/Prisma operations touched.

## 3. Completed Work
- Verified `git show-ref` confirms confirmed branch name `feat/review-checkout-payment-webhooks-invoices` does not exist locally or remotely.
- Verified `F-03` semantics directly from source:
  - `refund.service.ts:174-179` checks `ctx.actor.kind === "staff" ? ctx.actor.staffId : undefined`.
  - `refund.controller.ts:10-15` and `reconciliation.controller.ts:6-11` live exclusively on `/admin/v1` behind `requireStaff` + `requireStaffCan(...)`, where `requireStaff` is the sole writer of `req.ctx` (`actor.kind === "staff"`). Tightening `requireCtx` to `if (!req.ctx || req.ctx.actor.kind !== "staff")` makes `STAFF_ACTOR_REQUIRED` a 100% exact semantic match.
- Verified `Q3 = Option B` (`A-01`) authoritative source directly from `prisma/seed/platform.seed.ts:588-596` and `src/modules/catalog/addons/addon-eligibility.ts` (exported from `src/modules/catalog/index.ts:39-46`):
  - `catalog.addon_plan_eligibility` is definitively seeded as `{ shared_mailbox: ["lite", "basic"], personal_meeting_hours: ["personal_plus", "personal_pro"] }` (unlisted add-ons are unrestricted).
  - Removing hardcoded `ADDON_PLAN_AVAILABILITY` (dead `"meetings"` key and hardcoded `meeting_capacity_150` exclusion) and using `isAddonEligibleForPlan` aligns `GET /api/v1/billing/addons` 100% with `quote()` and `quote/addons` / `checkout/addons` with zero invented rules and zero blockers.
  - Identified existing test `src/modules/billing/subscriptions/subscription.routes.test.ts:536-580` that asserted `meeting_capacity_150` → `false` on `pro` via the deleted hardcoded table; planned for update in Stage 2.

## 4. Remaining Work
- Stage 2 branch creation (`feat/review-checkout-payment-webhooks-invoices` from freshly fetched `origin/main`), approved code changes (`F-01`, `F-02`, `F-03`, `A-01`), automated tests, offline verification, and documentation.
- Separately approved Stage 4 live local Docker verification (27 requests × `ar`/`en`, invoice PDF download & Arabic visual check, Postman sync + JSON validation, manifest-scoped cleanup, Markdown + PDF report).
- Separately approved Stage 3 Git commit & push.

## 5. Decisions and Questions
- **Confirmed Final Decisions (`Q1`–`Q3`):**
  - `Q1`: Exact branch name `feat/review-checkout-payment-webhooks-invoices` (not yet created).
  - `Q2`: `F-01` APPROVED; `F-02` APPROVED; `F-03` APPROVED (semantic check verified); `F-04` OPTION B (Report-Only → `R-09`; keep 3 `.strict()` GET query schemas unchanged).
  - `Q3`: `R-01` OPTION B APPROVED (`A-01`: align `listBillingAddons` with `isAddonEligibleForPlan` / `catalog.addon_plan_eligibility`).
  - `R-02`–`R-08` (plus `R-09`): Strictly Report-Only.
- **Rejected Proposals:** `F-04` code edit (`Q2`), keeping `R-01` report-only (`Q3 = Option A`).
- **Pending Questions:** None.

## 6. Approvals and Restrictions
- **Explicitly Approved:** Stage 1 discovery & Rev. 2 planning only.
- **Unauthorized (Require Explicit Approval):** Stage 2 implementation, Git branch creation/switching, editing source/test/Postman/schema files, DB/Prisma/seed commands, live Stage 4 HTTP execution, Git commit/push.

## 7. Git State
- **Current Branch:** `feat/send-KumoMTA` (`HEAD` `fcc6f0c`, 1 commit ahead of `origin/main` `12dbba8`; zero diff in billing/webhooks/catalog/Postman folders 21–23).
- **Working Tree:** Clean on tracked files; `AGENT/` is gitignored.
- **Stashes:** All 11 pre-existing stashes (`stash@{0}`–`stash@{10}`) preserved untouched.
- **Commit / Push Status:** None performed.

## 8. Verification Results
- Read-only discovery & verification only (no build/test/DB commands executed in Stage 1).
- Verified Node `v24.21.0`, `@prisma/client` `7.10.1`, `@prisma/adapter-mariadb` installed.

## 9. Blockers and Risks
- **Blockers:** None. Authoritative `catalog.addon_plan_eligibility` setting and `addon-eligibility.ts` helper fully support `A-01` (`Q3 = Option B`) without inventing fallback rules.
- **Report-Only Findings Preserved Untouched:** `R-02`–`R-09`.

## 10. Next Permitted Action
- Wait for explicit user approval to start **Stage 2** (which authorizes creating `feat/review-checkout-payment-webhooks-invoices` from freshly fetched `origin/main` and implementing `F-01`, `F-02`, `F-03`, `A-01` + automated tests + offline verification + Stage 2 docs).
- **Requires Explicit User Approval:** Stage 2 start, Stage 4 live verification, and Stage 3 Git commit/push each require separate explicit approval.

## 11. Evidence and References
- Plan (Rev. 2): `AGENT/features/review-day4-billing-checkout-webhooks/IMPLEMENTATION_PLAN.md`
- Authoritative eligibility helper: `src/modules/catalog/addons/addon-eligibility.ts` & `prisma/seed/platform.seed.ts:588-596`
- Staff auth middleware: `src/core/auth/staff-auth.ts:146-154`

## 12. Handoff Notes
- Do not edit `docs/postman/Mail-Real all team.postman.json` until Stage 4 is separately authorized.
- Run Jest via `npm test -- ...` (required for `--experimental-vm-modules`).
- Delivering the final Stage 4 PDF report to Ahmed is the user's manual action.

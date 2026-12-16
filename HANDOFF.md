# Task Handoff — Platform Abuse & Fraud Queue (`platform-abuse-reports`)

**Last Updated:** 2026-12-16 12:30 +02:00
**Current Status:** Awaiting Approval
**Current Workflow:** Stage 1 (Plan Revision v3 Complete — Plan-Only)
**Last Updated By:** Current task agent

## 1. Task Objective
- Maintain the Stage 1 implementation plan for the Platform Abuse & Fraud Queue (`abuse_reports` in `src/modules/platform/`, plus intakes, detectors, enforcement, and event handlers in `identity`, `personal`, `mail`, `billing`, `send`, and `integrations/mail-server`), updated to **Revision v3** after incorporating user-confirmed decisions for `Q1`–`Q6` and `OQ-1`–`OQ-12`.
- References: `Mail_Real_BRD_v1.8` (§5.2, §16, §17, §25, `FR-PER-20`, `FR-VWR-07`, `L-14`, `BR-18`, `BR-21`, `BR-26`, `FR-DLV-02`), `Mail_Real_Schema_Lessons`, `Mail_Real_Backend_Architecture` (§§4–5, §11–13), `MailReal-Desktop-Complete.html` (screens `11.11`, `8.9`, `10.1`, `13.3`).

## 2. Current State
- **Stage 1 (Plan Revision v3):** Complete. All 18 confirmed decisions (`Q1`–`Q6` and `OQ-1`–`OQ-12`) are integrated and cross-checked against actual source files.
- **Last completed step:** Updated `AGENT/features/platform-abuse-reports/IMPLEMENTATION_PLAN.md` (v3) and this `HANDOFF.md`.
- **Approval boundary:** Strictly **Stage 1 Plan-Only**. Do **NOT** begin Stage 2 implementation, schema/migration edits, test changes, or branch/worktree creation until the user resolves remaining questions (`RQ-1`–`RQ-12`) and gives explicit Stage 2 approval.

## 3. Completed Work
- Verified actual source code for every `OQ-1`–`OQ-12` technical consequence:
  - `src/modules/send/events/dedupe-key.ts` (confirmed `buildResultEventKey` distinguishes independent recipient complaints and rejects replays).
  - `src/core/security/encryption.ts` & `src/config/send-tracking-keys.ts` (verified encryption & key-separation conventions for HMAC IP hashing).
  - `src/modules/identity/auth/{auth.service,viewer-auth.service,signup-guard.service}.ts` & `src/modules/identity/personal/personal.service.ts` (verified all `blocked_duplicate` sites and discovered Personal `TRIAL_ALREADY_USED` does not currently write `blocked_duplicate` to `signup_attempts`).
  - `prisma/migrations/20261021160000_billing_init/migration.sql` & `20261112130000_invoices_created_at/migration.sql` (verified `payments.invoice_id` is `NOT NULL` `RESTRICT` FK → `invoices(id)` and `invoices.created_at` is `NOT NULL`; verified 3-step non-deploy-time backfill covers 100% of existing rows with zero orphans).
  - `src/integrations/mail-server/{mail-server.interface,index}.ts` (confirmed `MAIL_SERVER_PROVIDER='real'` is unimplemented `[REAL-MS]`, designed normative `MailServer.verifyReceivedMessage` contract).
  - `src/modules/platform/notifications/{notification.service,notification.jobs}.ts` (verified channel-prefixed SHA-256 `dedupe_key`, 5 BullMQ retries, and at-least-once delivery semantics).
  - `src/core/events/outbox-relay.ts` (verified global head-of-line blocking risk and documented platform-level outbox relay hardening independently of `abuse_reports`).
- Saved `IMPLEMENTATION_PLAN.md` v3 with confirmed `Q1`–`Q6` & `OQ-1`–`OQ-12` clearly separated from remaining open questions `RQ-1`–`RQ-12`.

## 4. Remaining Work
- Obtain user confirmation on remaining open questions `RQ-1`–`RQ-12` (blocking items: `RQ-1`, `RQ-2`, `RQ-4`, `RQ-5`, `RQ-7`, `RQ-8`, `RQ-10`, `RQ-11`; non-blocking confirmations: `RQ-3`, `RQ-6`, `RQ-9`, `RQ-12`).
- Receive explicit Stage 2 approval.
- After explicit Stage 2 approval: create isolated Git worktree on `feat/platform-abuse-fraud-queue` from fetched `origin/main` (`73fee03`), implement, run offline checks/tests, update docs/Postman, and stop before Pre-PR Gate / Stage 3.

## 5. Decisions and Questions
- **Confirmed & locked (do NOT re-ask):**
  - `Q1=A`, `Q2=B`, `Q3=A` (secure), `Q4=A`, `Q5` (3 open Personal spam; 5 blocked signups / 60m; 5 failed payments / 30m + `payments.created_at` Option B), `Q6(1)=A`, `Q6(2)=B` (safe composable MailServer pause/resume).
  - `OQ-1=A` (1 report per distinct Send complaint event).
  - `OQ-2=A` (`subject_ip_hash`, `handled_at`, non-PII `details` with masked subnet hint; reasons/notes in `audit_log.after`; no `abuse_reports.note`).
  - `OQ-3=A` (IP-only: `422` on `block`, allow `dismiss` & `acknowledge` with distinct audit, no tenant-block event).
  - `OQ-4=A` (qualifying signup results: `blocked_ip_limit`, `blocked_captcha`, `blocked_duplicate`; exclude `created`, `blocked_cap`, `failed_otp`).
  - `OQ-5=C` (`MailServer.verifyReceivedMessage` contract; `[REAL-MS]` external dependency documented).
  - `OQ-6=A` (`super_admin`, `deliverability`, `support` can file staff reports; `support` cannot dismiss/block).
  - `OQ-7=B` (`payments.created_at NOT NULL`, 3-step migration backfilled from associated `invoices`, `DEFAULT CURRENT_TIMESTAMP(3)` for new rows).
  - `OQ-8=A` (Personal spam suspension disables outgoing sending only, preserves base incoming mail, dashboard & meetings remain accessible; composable MailServer recomputation).
  - `OQ-9=B` (keep full rolling window `[now - window, now]` after dismissal; preserve open-report deduplication; new report is a distinct record).
  - `OQ-10=A` (add `reporter_user_id` + `source_ref` with race-safe uniqueness; count distinct eligible reporters; protect reporter identity).
  - `OQ-11=B` (bilingual `ar`/`en` owner email + in-app notification on Personal automatic spam suspension; no reporter/IP/detector leak).
  - `OQ-12=B+A` (persist `enforcement_status` + bounded `enforcement_error`, keep honest API response `enforcement: { status: "queued" }`, operational alerting on failure, separate platform-level outbox relay hardening proposal).
- **Remaining open questions (`IMPLEMENTATION_PLAN.md` §3.2):** `RQ-1` through `RQ-12`.

## 6. Approvals and Restrictions
- **Explicitly approved operations:** Stage 1 plan revision (`IMPLEMENTATION_PLAN.md` and `HANDOFF.md`) and read-only source/git inspection only.
- **Unauthorized operations (strictly forbidden until explicit separate approval):**
  - Any Stage 2 code, Prisma schema, migration, seed, test, or Postman changes.
  - Creating/switching Git branches or worktrees.
  - Any `prisma migrate`, `prisma generate`, `db:seed`, or database operations.
  - Any `git commit`, `git push`, `stash`, `reset`, or `clean`.

## 7. Git State
- **Current branch:** `feat/personal-meeting-rules`
- **HEAD commit:** `15d92d7d50618a242f5a43833947c17749324cc1`
- **Fetched `origin/main`:** `73fee0338b090b0f487354f5d94f919d38e9bdc0`
- **Target Stage 2 branch (not yet created):** `feat/platform-abuse-fraud-queue`
- **Working-tree status:** Pre-existing unrelated change `M docs/postman/Mail-Real all team.postman.json` preserved completely untouched.
- **Commit/push status:** Nothing committed or pushed.

## 8. Verification Results
- **Commands executed:** Read-only `git status --short --branch` and read-only file/migration inspections only.
- **Not executed (Stage 1 restriction):** No build, lint, typecheck, Jest, Prisma, or DB commands.

## 9. Blockers and Risks
- **`[REAL-MS]` External MailServer Dependency (`OQ-5=C`, `RQ-4`):** Real MailServer adapter is not yet selected/implemented in the backend; production recipient reporting depends on the future MailServer implementing `verifyReceivedMessage`.
- **Outbox Relay Global Head-of-Line Risk (`OQ-12`, `RQ-5`):** `outbox_events` has no backoff/DLQ; abuse critical handlers must never throw on permanent refusals, and a platform-level outbox hardening task is needed.
- **Personal `blocked_duplicate` Telemetry Gap (`RQ-12`):** `personal.service.ts` does not currently write `blocked_duplicate` rows on `TRIAL_ALREADY_USED`.

## 10. Next Permitted Action
- Wait for the user to review `IMPLEMENTATION_PLAN.md` v3, decide `RQ-1`–`RQ-12`, and issue explicit approval before any Stage 2 work begins.

## 11. Evidence and References
- Plan v3: `AGENT/features/platform-abuse-reports/IMPLEMENTATION_PLAN.md`
- Verified source/migration files: `src/modules/send/events/dedupe-key.ts`, `src/core/security/encryption.ts`, `src/config/send-tracking-keys.ts`, `src/modules/identity/auth/{auth.service,viewer-auth.service,signup-guard.service}.ts`, `src/modules/identity/personal/personal.service.ts`, `prisma/migrations/20261021160000_billing_init/migration.sql`, `prisma/migrations/20261112130000_invoices_created_at/migration.sql`, `src/integrations/mail-server/{mail-server.interface,index}.ts`, `src/modules/platform/notifications/{notification.service,notification.jobs}.ts`, `src/core/events/outbox-relay.ts`.

## 12. Handoff Notes
- `Q1`–`Q6` AND `OQ-1`–`OQ-12` are ALL user-confirmed — do NOT re-ask them.
- Only `RQ-1`–`RQ-12` remain open.
- Preserve `docs/postman/Mail-Real all team.postman.json` on `feat/personal-meeting-rules` untouched.

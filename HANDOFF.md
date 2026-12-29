# Task Handoff — Send KumoMTA Outbound Adapter & Delivery-Result Ingest

**Last Updated:** 2026-12-29 11:58 +02:00  
**Current Status:** Awaiting Approval (Stage 1 Rev. 3 Final Review Complete; Stage 2 NOT Authorized)  
**Current Workflow:** Stage 1  
**Last Updated By:** Current task agent

## 1. Task Objective
- Connect Mail Real Send to KumoMTA (`ghcr.io/kumocorp/kumomta`) as the outbound MTA behind `MailServer` (`submit`, `getSubmissionStatus`, `onDeliveryResults`, `setSendingIp`, `getSendingIp`, `ensureDomain`, `setDomainSending`, `removeDomain`), add internal-only endpoints (`POST /internal/kumomta/events` + authenticated read-only internal config endpoints), and provide declarative reference KumoMTA templates under `infra/kumomta/`.
- Intended feature branch: `feat/send-KumoMTA` *(destination only — NOT created during Stage 1)*.
- References: BRD v1.8 (`FR-API-07`, `FR-API-09`, `FR-API-11`, `FR-API-12`, `FR-DLV-02`, `FR-DLV-03`, `FR-DLV-04`, `BR-17`, `BR-18`, `BR-19`, `BR-26`), Architecture §14/§18/§20, KumoMTA docs (`docs.kumomta.com`).
- Authoritative plan: `AGENT/features/send-kumomta-adapter/IMPLEMENTATION_PLAN.md` (Rev. 3).

## 2. Current State
- Stage 1 Rev. 3 (comprehensive plan audit against original task requirements and actual codebase) is **complete**.
- Last completed step: Audited and corrected 9 technical gaps/contradictions directly in `IMPLEMENTATION_PLAN.md` (Rev. 3) and synchronized this `HANDOFF.md` with freshly verified Git state.
- Current approval boundary: **Hard stop at Stage 1.** Stage 2 is **NOT** authorized. Zero source files, schemas, migrations, seeds, tests, Postman files, infra files, or Git branches were modified or created.

## 3. Completed Work
- Completed full read-only codebase audit against: `src/core/db/tenant-scope.ts`, `src/core/errors/error-codes.ts`, `src/core/http/{create-app.ts,error-handler.ts,validate.ts,cookie-origin-guard.ts}`, `src/modules/domains/domains/{domain.service.ts,domains.public.ts,dns-records.ts}`, `src/modules/domains/{domains.events.ts,dns-checks/dns-check.service.ts}`, `src/modules/mail/{mail.events.ts,mail.jobs.ts}`, `src/modules/send/{send.jobs.ts,index.ts}`, `src/modules/send/events/{event.service.ts,event.schemas.ts,event.repository.ts,dedupe-key.ts}`, `src/modules/send/ip-pools/{ip-pool.schemas.ts,ip-pool.jobs.ts,ip-pool.service.ts,ip-selection.service.ts}`, `src/integrations/mail-server/{index.ts,mail-server.interface.ts,fake.mail-server.ts}`, `src/apps/{api.ts,worker.ts,route-guards.test.ts}`, `src/config/env.ts`, `src/core/logger/logger.ts`.
- Identified and resolved 9 concrete technical issues in Rev. 3 of `IMPLEMENTATION_PLAN.md`:
  1. Multi-recipient `/api/inject/v1` vs `http_message_generated` self-collision fixed via per-recipient atomic Redis `SET mta:kumo:dedupe:<messageId>:<sha256(recipientLower)> "accepted:<spoolId>" NX EX <ttlSec>` + MySQL `recipient_hashes JSON` (zero PII) + 1-RTT `MGET` in `getSubmissionStatus`.
  2. `mta_domains` nullable DKIM pair (`CHECK ((dkim_selector IS NULL) = (dkim_private_key_enc IS NULL))`) so `setDomainSending` before `ensureDomain` never drops state or triggers `decrypt("")`.
  3. Zero-silent-drop guard (`503` if 0 `onDeliveryResults` handlers registered) + registering `mailServer.onDeliveryResults(deliveryResultService.enqueue)` inside `startApiServer()` (not module top-level, avoiding test-time `fakeMailServer.calls` pollution).
  4. Exact PascalCase Prisma model names (`MtaSendingIp`, `MtaDomain`, `MtaSubmissionDedupe`) for `PLATFORM_GLOBAL_MODELS` in `src/core/db/tenant-scope.ts`.
  5. IPv6 canonicalization parity (`canonicalIp` via WHATWG URL serializer) matching `ip-pool.schemas.ts`.
  6. Exact `error-handler.ts` HTTP status alignment (`400 VALIDATION_FAILED` for malformed JSON syntax, `413 PAYLOAD_TOO_LARGE` for `> 10mb`, `422 VALIDATION_FAILED` for Zod failures).
  7. Strict `deliveryResultSchema` normalization (`<...>` recipient bracket stripping, UUID validation, `<= 65_535` `smtpResponse` cap, non-NaN `occurredAt`).
  8. Accurate domain deletion/takeover lifecycle documentation (`domainService.deleteDomain` forbids deleting verified domains; `domains.domain_released` + `domains.domain_verified` behavior).
  9. Kept `src/apps/worker.ts` 100% untouched by using throttled, bounded, detached `pruneExpiredSubmissionDedupe()` (plus standalone method) instead of modifying `worker.ts`.
- Verified live Git state (2026-12-29): `feat/workspace-hardening-and-staging-integrations` is now committed at `7099a73` with a clean working tree (`0` dirty lines); `origin/feat/send-KumoMTA` does not exist yet.

## 4. Remaining Work
- Receive explicit Stage 2 authorization from the user.
- Verify `origin/main` includes the user's merged workspace-hardening work and that the existing worktree is clean, update local `main` against latest `origin/main`, and create `feat/send-KumoMTA` in the existing worktree (Q5).
- Execute Stage 2 implementation, offline unit/route tests against a local `node:http` fake KumoMTA server, offline verification (`npx prisma validate`, `npm run check:circular`, `npm run lint`, `npm run typecheck`, Jest), Postman update, `infra/kumomta/` reference templates, PR description, and implementation report.
- Separately approved Pre-PR Verification Gate (applying prepared `mta_kumomta_state` migration, `prisma generate`, real MySQL/Redis checks) and Stage 3 Git publish.
- Infrastructure-gated live verification (AC-1, AC-2 live bounce, AC-4 live auto-pause, AC-5 firewall check, live `Expiration` payload spot check) once external blockers are resolved.

## 5. Decisions and Questions
- **Approved Decisions (Locked):**
  - **Q1 — Option 1A:** Durable MySQL tables (`mta_sending_ips`, `mta_domains` with AES-256-GCM encrypted `dkim_private_key_enc`, `mta_submission_dedupe` with `recipient_hashes`) + authenticated read-only internal config endpoints + per-recipient Redis `SET NX EX` fast-path dedupe inside KumoMTA Lua.
  - **Q2 — Option 2A:** `POST /internal/kumomta/events` in `src/apps/api.ts` + fail-closed trusted-client-IP CIDR allowlist (`KUMOMTA_WEBHOOK_ALLOWED_IPS`, `KUMOMTA_TRUST_PROXY=false` default / `KUMOMTA_TRUSTED_PROXY_IPS` when enabled) + timing-safe 32-byte+ Bearer secret (`KUMOMTA_WEBHOOK_SECRET`) + Nginx `/internal/*` block + `503` on enqueue failure or 0 handlers.
  - **Q3 — Option 3A:** Conservative hard vs. soft bounce classification + conditional `Expiration` → `bounced (soft)` only when terminal `Expiration` is reliably correlated to UUID `messageId` and individual `recipient`(s).
  - **Q4 — Option 4A:** Declarative reference templates under `infra/kumomta/` (`init.lua`, `shaping.toml`, `docker-compose.kumomta.yml`, `README.md`), zero real secrets, explicit Ops caveats.
  - **Q5 — Existing Worktree Only:** Intended branch `feat/send-KumoMTA` created from updated `main` inside the existing worktree only after Stage 2 authorization and verification of clean worktree + merged `origin/main` (no sibling worktree).
- **Pending Approval Questions:** None. Only explicit Stage 2 authorization (and resolution of the external blockers for live deployment/E2E) remains.

## 6. Approvals and Restrictions
- **Approved:** Stage 1 planning, decisions Q1–Q5, intended branch name `feat/send-KumoMTA`, and comprehensive Stage 1 plan review.
- **Unauthorized (strictly prohibited until separate explicit approval):**
  - Stage 2 implementation (code, tests, Prisma schema, migrations, seeds, Postman, `infra/kumomta/`).
  - Branch creation (`feat/send-KumoMTA`), branch switching, worktree creation, staging, committing, pushing, merging.
  - `prisma generate`, `prisma migrate`, `db:seed`, `db push`, `npm install`, Docker commands, or any DB/Redis operations.
  - Stage 4 live HTTP testing.

## 7. Git State
- **Current branch:** `feat/workspace-hardening-and-staging-integrations` (tracking `origin/feat/workspace-hardening-and-staging-integrations`).
- **HEAD commit:** `7099a73` (`fix(workspace): harden self-disable, account switching, seat/quota integrity, DNS verify states & API contracts`).
- **Parent / `origin/main` observed:** `2808da8` (`Merge pull request #127 from metasoftware-2030/feat/personal-backend-completion`) — `7099a73` is committed/pushed on the feature branch, pending merge to `origin/main`.
- **Working-tree status:** Clean (`git status --short` returned 0 lines; `AGENT/` is gitignored).
- **Remote `feat/send-KumoMTA`:** Verified absent (`git ls-remote --heads origin feat/send-KumoMTA` returned empty).
- **Stage 1 files updated (gitignored under `AGENT/`):**
  - `AGENT/features/send-kumomta-adapter/IMPLEMENTATION_PLAN.md` (Rev. 3)
  - `AGENT/features/send-kumomta-adapter/HANDOFF.md`
- **Commit/push status:** None by this task.

## 8. Verification Results
- Read-only code inspection and Git state commands executed (`git status`, `git branch`, `git log`, `git ls-remote`, file reads of core HTTP/DB/error/domain/mail/send files).
- No code build, lint, typecheck, Prisma, DB, Redis, Docker, or Jest commands executed during Stage 1.

## 9. Blockers and Risks
- **Explicit Original Task Blockers (Preserved Unchanged):**
  1. Mail-server software choice approval (`Architecture §20`).
  2. Provisioned Egypt-hosted KumoMTA server (`BR-26`): static sending IPs, outbound port 25 open, PTR records, and DNS for `_spf.mailreal.eg` and `bounce.mailreal.app`.
  *(Blocks live AC-1/AC-2/AC-4/AC-5 server verification and production deployment; offline Stage 2 implementation + fake-HTTP-server testing is separately authorizable by the user.)*
- **Pre-Stage-2 Git Merge Prerequisite (Q5):** `feat/workspace-hardening-and-staging-integrations` (`7099a73`) is committed and pushed cleanly, but `origin/main` is still at `2808da8` (not yet merged as of 2026-12-29 11:58 +02:00). Before creating `feat/send-KumoMTA` in Stage 2, verify `origin/main` has the intended merged base.
- **Documented Technical Limitations (`IMPLEMENTATION_PLAN.md` §10.1):**
  1. Simultaneous double-failure window (Node crash after KumoMTA accept before MySQL `accepted` + Redis data loss before recovery) degrades to at-least-once (mitigated by Redis AOF).
  2. Millisecond KumoMTA hook-to-spool crash window has at-most-once bias due to fail-closed Redis `SET NX EX` ordering.
  3. `KUMOMTA_DEDUPE_TTL_HOURS` (`72h` default, `168h` max) is shorter than `send.jobs.ts`'s 31-day reconciler window.
  4. Exact `Expiration` `response` payload fields on unloaded expired messages require live spot-checking against the deployed `ghcr.io/kumocorp/kumomta` image version.

## 10. Next Permitted Action
- **STOP and wait** for explicit Stage 2 authorization from the user (and confirmation that `origin/main` is at the intended merged base for creating `feat/send-KumoMTA` in the existing worktree).
- No Stage 2 or Git write action is authorized yet.

## 11. Evidence and References
- `AGENT/features/send-kumomta-adapter/IMPLEMENTATION_PLAN.md` (Rev. 3)
- `src/core/db/tenant-scope.ts`, `src/core/errors/error-codes.ts`, `src/core/http/{error-handler.ts,validate.ts,cookie-origin-guard.ts}`
- `src/modules/domains/domains/domain.service.ts`, `src/modules/send/ip-pools/ip-pool.schemas.ts`, `src/modules/send/events/{event.schemas.ts,event.repository.ts}`
- `src/integrations/mail-server/{index.ts,mail-server.interface.ts,fake.mail-server.ts}`, `src/apps/{api.ts,worker.ts}`

## 12. Handoff Notes
- Do NOT create `feat/send-KumoMTA` or edit any source/schema/test/infra file until explicit Stage 2 authorization is received.
- Per Q5, when Stage 2 is authorized, verify clean worktree and updated `main` against latest `origin/main` inside the existing worktree; stop and report if dirty or if `origin/main` does not match the expected merged base.

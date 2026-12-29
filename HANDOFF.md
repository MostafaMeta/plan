# Task Handoff — Send KumoMTA Outbound Adapter & Delivery-Result Ingest

**Last Updated:** 2026-12-29 12:55 +02:00  
**Current Status:** Awaiting Approval (Stage 1 Rev. 4 Technical Gap Resolution Complete; Stage 2 NOT Authorized)  
**Current Workflow:** Stage 1  
**Last Updated By:** Current task agent

## 1. Task Objective
- Connect Mail Real Send to KumoMTA (`ghcr.io/kumocorp/kumomta`) as the outbound MTA behind `MailServer` (`submit`, `getSubmissionStatus`, `onDeliveryResults`, `setSendingIp`, `getSendingIp`, `ensureDomain`, `setDomainSending`, `removeDomain`), add internal-only endpoints (`POST /internal/kumomta/events` + TLS-protected, read-only internal config endpoints), and provide declarative reference KumoMTA templates under `infra/kumomta/`.
- Intended feature branch: `feat/send-KumoMTA` *(destination only — NOT created during Stage 1)*.
- References: BRD v1.8 (`FR-API-07`, `FR-API-09`, `FR-API-11`, `FR-API-12`, `FR-DLV-02`, `FR-DLV-03`, `FR-DLV-04`, `BR-17`, `BR-18`, `BR-19`, `BR-26`), Architecture §14/§18/§20, KumoMTA docs (`docs.kumomta.com`).
- Authoritative plan: `AGENT/features/send-kumomta-adapter/IMPLEMENTATION_PLAN.md` (Rev. 4).

## 2. Current State
- Stage 1 **Rev. 4** (evidence-based resolution of all 9 technical findings against project source code and KumoMTA documentation) is **complete**.
- Last completed step: Audited all 9 findings against exact project files/symbols and KumoMTA documentation, updated `IMPLEMENTATION_PLAN.md` to Rev. 4, and synchronized this `HANDOFF.md` with freshly verified Git state.
- Current approval boundary: **Hard stop at Stage 1.** Stage 2 is **NOT** authorized. Zero source files, schemas, migrations, seeds, tests, Postman files, infra files, or Git branches were modified or created.

## 3. Completed Work
- Completed full read-only codebase inspection covering:
  - `src/integrations/mail-server/{index.ts,mail-server.interface.ts,fake.mail-server.ts}`
  - `src/modules/send/{index.ts,send.jobs.ts}`
  - `src/modules/send/emails/{email.service.ts,email.repository.ts,email.schemas.ts,email-payload.store.ts}`
  - `src/modules/send/events/{event.service.ts,event.schemas.ts,event.repository.ts,dedupe-key.ts}`
  - `src/modules/send/ip-pools/{ip-pool.schemas.ts,ip-pool.jobs.ts,ip-pool.service.ts,ip-selection.service.ts,ip-pool.repository.ts}`
  - `src/modules/domains/{domains/domain.service.ts,domains/domains.public.ts,domains/dns-records.ts,dns-checks/dns-check.service.ts}`
  - `src/modules/mail/{mail.events.ts,mail.jobs.ts}`
  - `src/core/db/tenant-scope.ts`, `src/core/errors/error-codes.ts`, `src/core/http/{create-app.ts,error-handler.ts,validate.ts,cookie-origin-guard.ts}`, `src/core/logger/logger.ts`, `src/config/env.ts`, `src/apps/{api.ts,worker.ts}`
- Resolved all 9 Rev. 4 technical findings in `IMPLEMENTATION_PLAN.md` (Rev. 4) without touching forbidden files (`send.jobs.ts`, `fake.mail-server.ts`, `event.service.ts`, `event.schemas.ts`, `ip-pools/*`, `worker.ts`, `mail.jobs.ts`):
  1. **HTTP `5xx` safety:** Classified ALL HTTP `5xx` (plus `408`/`429`/resets/timeouts/truncated/partial `200`) conservatively as `outcome_unknown` and preserved `mta_submission_dedupe` `in_flight` rows; only proven pre-accept errors (`ECONNREFUSED`, `401`/`403`, `400`/`413`/`422`, HTTP `200` with `0` accepted & `0` dup) delete fenced `in_flight`.
  2. **Immutable `messageId` fingerprint:** Added `submission_fingerprint CHAR(64) NOT NULL` + `tenant_id CHAR(36) NOT NULL` on `mta_submission_dedupe` (canonical `submit-fp-v1` over all delivery-affecting fields, excluding `sourceIp`/`tags`), rejecting mismatched reuse with `MailServerValidationError` without sending or modifying original state.
  3. **Fail-closed Redis data-loss recovery:** Added `mta:kumo:dedupe:ready_epoch` sentinel enforced atomically in both Node `submit()` and KumoMTA's Redis Lua `EVAL`; single-runner `rehydrateDedupeCache()` via `system_locks` (`mta_kumomta_redis_rehydrate`) rebuilds `accepted` keys, conservatively marks `in_flight` keys as `"inflight_post_flush"` + alerts Ops, verifies consistency, and publishes `ready_epoch` strictly last.
  4. **DKIM private-key transport security:** Mandated HTTPS/TLS in production (`KUMOMTA_BASE_URL` + `/internal/kumomta/config/*`, optional mTLS), split credentials into independent 32-byte+ `KUMOMTA_WEBHOOK_SECRET` vs `KUMOMTA_CONFIG_SECRET` (rejected if equal) with `*_PREVIOUS` zero-downtime rotation, and gated `GET /internal/kumomta/config/domains/:name` on authoritative `domains` + `domain_dns_records` verification.
  5. **Tenant isolation on platform-global tables:** Added synchronous `KumoMtaAuthorityResolver` validation in `submit()` verifying `send_messages.tenant_id`, authoritative `domains` + `domain_dns_records`, and authoritative `ip_pools` + `ip_addresses` + `send_accounts` + `send.tier_ip_pools` (dedicated-pool exclusivity, zero fallback to another tenant's pool/domain).
  6. **Domain takeover & stale-job defense:** Added `domain_id`, `owner_tenant_id`, `dkim_key_sha256`, `config_version` to `mta_domains`; guarded `submit()` + KumoMTA `http_message_generated` generation headers (`X-MailReal-Domain-Id`, `X-MailReal-Dkim-Key-Sha256`) AND guarded `ensureDomain`/`setDomainSending` against stale `mail.ensure-domain` jobs from released owners (`mail.jobs.ts:568–599`).
  7. **Expiration & peer-only `smtpResponse` accuracy:** Removed fabricated `"451 4.4.7 ..."` fallback; emit real peer SMTP response only when `peer_address.addr` + valid SMTP code exist, else `smtpResponse: ""` + structured server-side `diagnostic` log; documented minimal `reason` schema extension as a separately approved future follow-up due to untouched `event.schemas.ts`/`event.service.ts`.
  8. **`resultId` stability & uniqueness:** Enforced mandatory non-empty `record.id` and valid `record.timestamp` (ignore if missing; never randomize) and expanded canonical `kumo:v1:<sha256>` inputs to 11 serialization-stable coordinates including `nodeid`, `kumoId`, `recipientNorm`, `timestampEpochMs`, `numAttempts`, `smtpCode`, `enhancedCode`, `bounceClass`, and `feedbackType`.
  9. **Deduplication retention vs. 31-day + unbounded `aged` reconciliation:** Decoupled MySQL retention (`KUMOMTA_MYSQL_DEDUPE_RETENTION_DAYS`, default `35`, range `32..90`) from Redis hot-cache TTL (`KUMOMTA_REDIS_DEDUPE_TTL_HOURS`, default `72`, range `24..168`), and guarded `pruneExpiredSubmissionDedupe()` with a batch `send_messages` status check so no `accepted` row is ever pruned while `status IN ('queued','sending')` (and `in_flight` rows are never TTL-pruned).

## 4. Remaining Work
- Receive explicit Stage 2 authorization from the user.
- Verify `origin/main` includes the user's merged workspace-hardening work and that the existing worktree is clean, update local `main` against latest `origin/main`, and create `feat/send-KumoMTA` in the existing worktree (Q5).
- Execute Stage 2 implementation, offline unit/route tests against a local `node:http` fake KumoMTA server, offline verification (`npx prisma validate`, `npm run check:circular`, `npm run lint`, `npm run typecheck`, Jest), Postman update, `infra/kumomta/` reference templates, PR description, and implementation report.
- Separately approved Pre-PR Verification Gate (applying prepared `mta_kumomta_state` migration, `prisma generate`, real MySQL/Redis checks) and Stage 3 Git publish.
- Infrastructure-gated live & pinned-image runtime verification once external blockers are resolved.

## 5. Decisions and Questions
- **Approved Decisions (Locked — Do Not Reopen):**
  - **Q1 — Option A (equivalent to Option 1A):** Durable MySQL tables (`mta_sending_ips`, `mta_domains` with AES-256-GCM encrypted `dkim_private_key_enc` + ownership/generation columns, `mta_submission_dedupe` with `tenant_id` + `submission_fingerprint` + `recipient_hashes`) + authenticated read-only internal config endpoints + fail-closed per-recipient Redis `SET NX EX` fast-path dedupe inside KumoMTA Lua.
  - **Q2 — Option 2A:** `POST /internal/kumomta/events` in `src/apps/api.ts` + fail-closed trusted-client-IP CIDR allowlist (`KUMOMTA_WEBHOOK_ALLOWED_IPS`, `KUMOMTA_TRUST_PROXY=false` default / `KUMOMTA_TRUSTED_PROXY_IPS` when enabled) + timing-safe 32-byte+ `KUMOMTA_WEBHOOK_SECRET` (with `*_PREVIOUS` rotation) + Nginx `/internal/*` block + `503` on enqueue failure or 0 handlers.
  - **Q3 — Option 3A:** Conservative hard vs. soft bounce classification + conditional `Expiration` → `bounced (soft)` with peer-only `smtpResponse` (never fabricated).
  - **Q4 — Option 4A:** Declarative reference templates under `infra/kumomta/` (`init.lua`, `shaping.toml`, `docker-compose.kumomta.yml`, `README.md`), zero real secrets, explicit Ops caveats.
  - **Q5 — Existing Worktree Only:** Intended branch `feat/send-KumoMTA` created from updated `main` inside the existing worktree only after Stage 2 authorization and verification of clean worktree + merged `origin/main` (no sibling worktree).
- **Pending Approval Questions:** None. Only explicit Stage 2 authorization (and resolution of the external blockers for live deployment/E2E) remains.

## 6. Approvals and Restrictions
- **Approved:** Stage 1 planning, decisions Q1–Q5, intended branch name `feat/send-KumoMTA`, and Rev. 4 technical gap resolution.
- **Unauthorized (strictly prohibited until separate explicit approval):**
  - Stage 2 implementation (code, tests, Prisma schema, migrations, seeds, Postman, `infra/kumomta/`).
  - Branch creation (`feat/send-KumoMTA`), branch switching, worktree creation, staging, committing, pushing, merging.
  - `prisma generate`, `prisma migrate`, `db:seed`, `db push`, `npm install`, Docker commands, or any DB/Redis operations.
  - Modifying untouched files (`send.jobs.ts`, `fake.mail-server.ts`, `event.service.ts`, `event.schemas.ts`, `ip-pools/*`, `worker.ts`, `mail.jobs.ts`).
  - Stage 4 live HTTP testing.

## 7. Git State
- **Current branch:** `feat/workspace-hardening-and-staging-integrations` (tracking `origin/feat/workspace-hardening-and-staging-integrations`).
- **HEAD commit:** `7099a73` (`fix(workspace): harden self-disable, account switching, seat/quota integrity, DNS verify states & API contracts`).
- **Parent / `origin/main` observed:** `2808da8` (`Merge pull request #127 from metasoftware-2030/feat/personal-backend-completion`) — `7099a73` is committed/pushed on the feature branch, pending merge to `origin/main`.
- **Working-tree status:** Clean (`git status --short` returned 0 lines; `AGENT/` is gitignored).
- **Remote `feat/send-KumoMTA`:** Verified absent (`git ls-remote --heads origin feat/send-KumoMTA` returned empty).
- **Stage 1 files updated (gitignored under `AGENT/`):**
  - `AGENT/features/send-kumomta-adapter/IMPLEMENTATION_PLAN.md` (Rev. 4)
  - `AGENT/features/send-kumomta-adapter/HANDOFF.md`
- **Commit/push status:** None by this task.

## 8. Verification Results
- Read-only code inspection, KumoMTA documentation review, and Git state commands executed (`git status`, `git branch`, `git log`, `git ls-remote`).
- No code build, lint, typecheck, Prisma, DB, Redis, Docker, or Jest commands executed during Stage 1.

## 9. Blockers and Risks
- **Explicit Original Task Blockers (Preserved Unchanged):**
  1. Mail-server software choice approval (`Architecture §20`).
  2. Provisioned Egypt-hosted KumoMTA server (`BR-26`): static sending IPs, outbound port 25 open, PTR records, and DNS for `_spf.mailreal.eg` and `bounce.mailreal.app`.
  *(Blocks live AC-1/AC-2/AC-4/AC-5 server verification and production deployment; offline Stage 2 implementation + fake-HTTP-server testing is separately authorizable by the user.)*
- **Pre-Stage-2 Git Merge Prerequisite (Q5):** `feat/workspace-hardening-and-staging-integrations` (`7099a73`) is committed and pushed cleanly, but `origin/main` is still at `2808da8` (not yet merged). Before creating `feat/send-KumoMTA` in Stage 2, verify `origin/main` has the intended merged base.
- **Pinned-Image Runtime Verification Dependencies (Cannot Be Proved Offline):**
  1. Exact `/api/inject/v1` `500`/`503` and partial-recipient behavior on the pinned `ghcr.io/kumocorp/kumomta` image (mitigated conservatively by treating all `5xx` as `outcome_unknown`).
  2. Exact `JsonLogRecord` fields (`peer_address`, `response`, `id`, `nodeid`, `num_attempts`, `bounce_classification`) emitted on `Expiration`, `OOB`, `Feedback`, and `Delayed` by the pinned image.
  3. Live Nginx/mTLS/firewall isolation, Redis AOF persistence, and `rehydrateDedupeCache` drill in staging.
- **Documented Unavoidable Limitations (`IMPLEMENTATION_PLAN.md` §10.4 & §8.2):**
  1. Simultaneous double-failure (Node crash after KumoMTA accept before MySQL `accepted` + full Redis wipe) holds affected `in_flight` rows in `unknown` (`inflight_post_flush`) to prevent duplicate re-injection; requires Ops reconciliation or Redis AOF.
  2. Millisecond KumoMTA hook-to-spool crash window has at-most-once bias due to fail-closed Redis `SET NX EX` ordering.
  3. Stuck `in_flight` row exceeding `KUMOMTA_REDIS_DEDUPE_TTL_HOURS` (`72h`) without reconciler running would lose Redis receipt (mitigated by 1-minute reconciler + 24h stale `in_flight` alert).
  4. Customer-facing `LogDetailDto.timeline` cannot display a separate `reason: "queue_expired"` field while `event.schemas.ts` and `event.service.ts` remain untouched (shows `bounced (soft)` with `smtpResponse: ""` instead of a fabricated SMTP string).

## 10. Next Permitted Action
- **STOP and wait** for explicit Stage 2 authorization from the user (and confirmation that `origin/main` is at the intended merged base for creating `feat/send-KumoMTA` in the existing worktree).
- No Stage 2 or Git write action is authorized yet.

## 11. Evidence and References
- `AGENT/features/send-kumomta-adapter/IMPLEMENTATION_PLAN.md` (Rev. 4)
- `src/integrations/mail-server/{index.ts,mail-server.interface.ts,fake.mail-server.ts}`
- `src/modules/send/{send.jobs.ts,emails/email.service.ts,emails/email.repository.ts,emails/email-payload.store.ts}`
- `src/modules/send/events/{event.service.ts,event.schemas.ts,event.repository.ts,dedupe-key.ts}`
- `src/modules/send/ip-pools/{ip-pool.schemas.ts,ip-selection.service.ts,ip-pool.repository.ts}`
- `src/modules/domains/{domains/domains.public.ts,dns-checks/dns-check.service.ts}`, `src/modules/mail/mail.jobs.ts`
- `src/core/db/tenant-scope.ts`, `src/core/errors/error-codes.ts`, `src/core/http/error-handler.ts`, `src/config/env.ts`, `src/apps/{api.ts,worker.ts}`

## 12. Handoff Notes
- Do NOT create `feat/send-KumoMTA` or edit any source/schema/test/infra file until explicit Stage 2 authorization is received.
- Per Q5, when Stage 2 is authorized, verify clean worktree and updated `main` against latest `origin/main` inside the existing worktree; stop and report if dirty or if `origin/main` does not match the expected merged base.

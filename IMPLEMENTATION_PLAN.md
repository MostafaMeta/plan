# Implementation Plan — Send KumoMTA Outbound Adapter & Delivery-Result Ingest (Rev. 4 — Technical Gap Resolution)

**Feature Folder:** `AGENT/features/send-kumomta-adapter/`  
**Intended Feature Branch:** `feat/send-KumoMTA` *(destination only — NOT created during Stage 1)*  
**Status:** Stage 1 (Rev. 4) — All 9 Technical Findings Resolved with Codebase & Documentation Evidence; **Stage 2 NOT Authorized**  
**Verified Repository Checkout (2026-12-29):** `feat/workspace-hardening-and-staging-integrations` at `7099a73` (clean working tree; not yet merged to `origin/main` at `2808da8`). Per Q5, Stage 2 will branch from updated `main` inside the existing worktree only after explicit Stage 2 authorization and verification that `main` matches the intended latest `origin/main`.

---

## 1. Scope, Requirements, and Acceptance Criteria

### 1.1 Business Goal & Problem Statement
Send currently delivers every message through the in-memory `FakeMailServer`, and `MAIL_SERVER_PROVIDER=real` throws `"not implemented yet"` (`src/integrations/mail-server/index.ts`). No outbound email leaves the server, and Send logs never record real `delivered`, `bounced`, `delivery_delayed`, or `complained` outcomes with the receiving server's response.

This task connects Send to **KumoMTA** (`ghcr.io/kumocorp/kumomta`, hosted inside Egypt per `BR-26`) as the outbound MTA behind the existing `MailServer` interface, and ingests KumoMTA delivery log records into the existing `onDeliveryResults` pipeline.

### 1.2 In Scope
1. **KumoMTA Outbound Adapter (`MailServer` Send Surface):**
   - Implement `submit`, `getSubmissionStatus`, `onDeliveryResults`, `setSendingIp`, `getSendingIp`, `ensureDomain`, `setDomainSending`, and `removeDomain` behind the existing `MailServer` interface.
   - Wire `MAIL_SERVER_PROVIDER=real` in `src/integrations/mail-server/index.ts` to instantiate `KumoMtaMailServer`.
   - Keep `MAIL_SERVER_PROVIDER=fake` strictly refused in `NODE_ENV=production` (enforced in both `src/config/env.ts` and `src/integrations/mail-server/index.ts`).
   - **Untouched Files (Hard Rule — Do NOT modify in Stage 1 or Stage 2):** `src/modules/send/send.jobs.ts`, `src/integrations/mail-server/fake.mail-server.ts`, `src/modules/send/events/event.service.ts`, `src/modules/send/events/event.schemas.ts`, `src/modules/send/ip-pools/*`, `src/apps/worker.ts`, `src/modules/mail/mail.jobs.ts`.
2. **HTTP Message Injection (`submit` → `POST /api/inject/v1`):**
   - Build the outbound message from `from`, `to`, `cc`, `bcc`, `replyTo`, `subject`, `html`, `text`, `attachments`, and `headers`, and inject via `POST /api/inject/v1` with `"template_dialect": "Static"` (so literal `{{ ... }}` in customer content/headers is never parsed as Mini Jinja).
   - Set `Message-ID: <messageId@fromDomain>` and `X-MailReal-Message-Id: <messageId>`.
   - Use VERP envelope sender `b+<messageId>@bounce.<fromDomain>` on `bounce.<fromDomain>`.
   - Keep `bcc` strictly in SMTP `recipients` (never in message headers).
   - Enforce immutable submission identity per `messageId` via a durable SHA-256 `submission_fingerprint` covering all delivery-affecting fields (rejecting any reuse of `messageId` with mutated payload via `MailServerValidationError` without sending or altering original state).
   - Deduplicate identical re-submissions of the same `messageId` durably in MySQL for **at least 35 days** (configurable `32..90` days, strictly exceeding both the `>= 24h` task requirement and `send.jobs.ts`'s 31-day `recent` reconciler horizon, with an active-message pruning guard covering the unbounded `aged` window) plus Redis fast-path (`>= 24h`, default `72h`): must not send a second email and must return `{ smtpResponse, deduplicated: true }`.
   - Treat all ambiguous outcomes — including **all HTTP `5xx` responses**, aborts (`options?.signal`), timeouts, socket resets, truncated bodies, and partial multi-recipient responses — conservatively as `MailServerSubmissionError("outcome_unknown", ...)` while preserving durable `in_flight` state.
   - Never log message bodies (`html`/`text`), attachments, raw headers, DKIM private keys, or credentials.
3. **Sending IPs, Tenant Isolation & Pool Authorization (`FR-DLV-03`, `FR-DLV-04`):**
   - Re-validate `sourceIp` authoritatively against `ip_addresses`, `ip_pools`, `send_accounts`, `platform_settings` (`send.tier_ip_pools`), and `mta_sending_ips` immediately before every `submit()` — enforcing dedicated-pool exclusivity, tier-to-pool mapping, `warming|active` + `!blocklisted` + MTA-confirmed version parity, and strict exclusion of `workspace`/`personal` pools with zero fallback to another tenant's pool.
   - Implement `setSendingIp(address, config, version)` and `getSendingIp(address)` with atomic monotonic `bigint` compare-and-set persisted durably in MySQL (`mta_sending_ips`), using identical IPv4/IPv6 canonicalization (`canonicalIp`) to `ip-pool.schemas.ts`.
4. **DKIM, Domain Lifecycle & Takeover Protection (`FR-API-07`, `BR-19`):**
   - Provision each domain's active `dkim_selector` and decrypted `dkim_private_key_enc` via `ensureDomain(name, dkimSelector, dkimPrivateKey)`, stored AES-256-GCM encrypted at rest in MySQL (`mta_domains`) alongside authoritative `domain_id`, `owner_tenant_id`, `dkim_key_sha256`, and monotonic `config_version`.
   - Guard `ensureDomain`, `setDomainSending`, and `submit` against domain takeover races (`dns-check.service.ts` releasing Tenant A → Tenant B verifying) so stale Tenant A jobs can never overwrite Tenant B's `mta_domains` row, disable Tenant B's sending, or sign Tenant A's email with Tenant B's DKIM key.
   - Sign every outbound message with the domain's active key; never fall back to unsigned sending.
5. **Internal Delivery-Result Ingestion & Read-Only Config Endpoints (`FR-API-09`, `FR-API-11`, `FR-API-12`, `FR-DLV-02`):**
   - Mount `POST /internal/kumomta/events` on `src/apps/api.ts` (Nginx/LB public `/internal/*` block + fail-closed trusted-client-IP CIDR allowlist + timing-safe 32-byte+ `KUMOMTA_WEBHOOK_SECRET` with zero-downtime `*_PREVIOUS` rotation).
   - Map single or batched KumoMTA JSON log records (`Delivery`, `Bounce`, `OOB`, `TransientFailure`, `Delayed`, `Feedback`, and conditionally `Expiration`) to `DeliveryResult` with accurate peer-only `smtpResponse` (never fabricating a fake SMTP response for local queue expirations) and stable, unique, byte-exact `resultId` (enforcing mandatory `id` + `timestamp` presence), passing each to registered `onDeliveryResults` handlers (`deliveryResultService.enqueue`).
   - Fail closed (`503 SERVICE_UNAVAILABLE`) if no `onDeliveryResults` handler is registered or if enqueueing fails.
   - Mount authenticated, read-only internal config endpoints (`GET /internal/kumomta/config/domains/:name` and `GET /internal/kumomta/config/sending-ips/:address`) gated by: (a) IP/CIDR allowlist, (b) **separate** 32-byte+ `KUMOMTA_CONFIG_SECRET` (`!== KUMOMTA_WEBHOOK_SECRET`, with `*_PREVIOUS` rotation), (c) **mandatory HTTPS/TLS** (plus optional mTLS verification) in `NODE_ENV=production`, (d) `Cache-Control: no-store, private`, and (e) authoritative `domains` + `domain_dns_records` verification before ever decrypting/returning a DKIM key.
6. **Declarative KumoMTA Reference Templates (`infra/kumomta/`):**
   - Provide `init.lua`, `shaping.toml`, `docker-compose.kumomta.yml`, and `README.md` with placeholders only (zero real secrets/keys/IPs) and explicit Ops review caveats (not a production-readiness claim).
7. **Automated Offline Tests:**
   - Jest suites for the mapper, adapter (running against a real local `node:http` fake KumoMTA server), MySQL/Redis consistency & fail-closed recovery logic, authority/takeover guards, and internal routes, plus `npx prisma validate`, `npm run check:circular`, `npm run lint`, and `npm run typecheck`.

### 1.3 Explicitly Out of Scope & Preserved Infrastructure Blockers
- **Already on `main` (do not rebuild or modify):**
  - `src/modules/send/send.jobs.ts`, `src/integrations/mail-server/fake.mail-server.ts`, `src/modules/send/events/event.service.ts`, `src/modules/send/events/event.schemas.ts`, `src/modules/send/ip-pools/*`, `src/apps/worker.ts`, `src/modules/mail/mail.jobs.ts`.
- **Deferred to the mailbox-server task:**
  - All mailbox, webmail, routing, shared-mailbox ACL, Sieve filter, account-state, export, and IMAP migration methods on `MailServer` (`setAccountState`, `readAccountState`, `ensureMailbox`, `removeMailbox`, `getUsage`, `setDomainRouting`, `getDomainRouting`, `setMailboxAccess`, `getMailboxAccess`, `setMailboxFilters`, `getMailboxFilters`, `copyMailboxMessagesBatch`, `appendMessages`, `exportMailboxMessages`, `findExistingKeys`, `validateFolder`, `listFolders`, `listMessages`, `getMessage`, `setFlags`, `moveMessage`, `sendMessage`, `saveDraft`, `search`).
- **Explicit Original Task Blockers (Preserved Verbatim — Unresolved External Prerequisites):**
  The original task description states that this work is **blocked until both of these are done**:
  1. **The mail-server choice is approved** (`Architecture §20 item 4`).
  2. **The KumoMTA server is ready:** static sending IPs (Egypt-hosted per `BR-26`), outbound port 25 open, PTR records, and DNS for `_spf.mailreal.eg` and `bounce.mailreal.app`.
  - *Scope boundary note:* Offline Stage 2 implementation and unit testing against a fake KumoMTA HTTP server (AC-3, code/log portion of AC-5, AC-6) can proceed only if the user explicitly waives/sequences the blockers for offline code delivery; live server delivery, pinned-image runtime checks, and production enablement (AC-1, AC-2 live bounce, AC-4 live auto-pause, AC-5 network/TLS isolation check) remain strictly blocked until both prerequisites are completed.

### 1.4 Acceptance Criteria Mapping
| # | Acceptance Criterion | Verification Mechanism |
|---|---|---|
| AC-1 | With `MAIL_SERVER_PROVIDER=real` on the server, a Send message reaches an external Gmail inbox with valid DKIM signature for the customer domain, `Return-Path` on `bounce.<domain>`, and source IP from the right pool. | Offline tests verify payload, headers, VERP `envelope_sender`, DKIM provisioning, domain generation binding, and authoritative IP/pool validation; live Gmail delivery remains blocked until the KumoMTA server & DNS/PTR prerequisites are ready. |
| AC-2 | A message to a non-existent address ends as `bounced` (`hard`) in Send logs with the receiving server's reason, adds the address to `suppressions`, and fires the customer webhook. | Offline test feeds KumoMTA `Bounce`/`OOB` (`InvalidRecipient`) through `POST /internal/kumomta/events` → `onDeliveryResults` → `DeliveryResultService.apply` asserting `bounced (hard)`, peer `smtpResponse`, suppression insert, and `send.event_created` outbox; live bounce requires live KumoMTA server. |
| AC-3 | Re-submitting the same `messageId` sends only one email and returns `deduplicated: true`. | Sequential, concurrent, multi-recipient, payload-fingerprint mismatch rejection, HTTP 5xx `outcome_unknown` recovery, Redis-flush fail-closed + rehydration, and 35-day/active-message retention unit tests against local fake KumoMTA HTTP server. |
| AC-4 | Real results crossing bounce/complaint thresholds pause the account using existing logic. | Verified via `DeliveryResult` feeding unchanged `DeliveryResultService` (`send_health_daily`) + existing `HealthService`; live E2E requires live KumoMTA server. |
| AC-5 | No message body or secret appears in logs, and KumoMTA's HTTP API is not reachable from outside. | Log-spy tests assert bodies/attachments/DKIM keys/tokens never appear in Pino logs or error messages; internal endpoint IP/CIDR + trusted-proxy + separate Bearer secrets + prod TLS enforcement tests verify fail-closed rejection; firewall/Nginx/mTLS isolation verified by Ops. |
| AC-6 | `npm run typecheck`, `npm run lint`, `npm run check:circular`, and all tests pass. | Executed offline in Stage 2 (reporting exact pass/fail counts and any pre-existing stale Prisma Client baseline until Pre-PR Gate runs `prisma generate`). |

---

## 2. Review Findings and Relevant BRD / Schema Lesson References

### 2.1 BRD v1.8 & Architecture References Reviewed
- **`FR-API-07`:** Domain authentication (SPF, DKIM, DMARC, Return-Path `bounce.<domain> -> bounce.mailreal.app`) via `src/modules/domains/domains/dns-records.ts`.
- **`FR-API-09`:** Per-message delivery timeline carrying the full receiving-server response (`smtpResponse`).
- **`FR-API-11`:** Customer HMAC-signed webhooks via existing `send.event_created` outbox.
- **`FR-API-12`, `BR-17`, `BR-18`:** Automatic suppression on `hard_bounce` and `complaint` (never on `soft` bounce); `complaint` is permanently non-removable.
- **`FR-DLV-02`:** Auto-pause on rolling 30-day bounce rate > 5% or complaint rate > 0.3% (warn at 2% / 0.1%).
- **`FR-DLV-03`, `FR-DLV-04`:** Separate Send IP pools (`send_trial`, `send_trusted`, `dedicated`) isolated from Workspace/Personal IPs.
- **`BR-19`:** Outbound sending prohibited when SPF/DKIM are not verified (`mail.ensure-domain` calls `setDomainSending`).
- **`BR-26`:** Data residency — KumoMTA, spool, DKIM keys, logs, MySQL, and Redis must reside inside Egypt.
- **Backend Architecture §14, §18, §20:** Single `MailServer` adapter boundary; KumoMTA selected as outbound MTA subject to formal approval blocker.

### 2.2 Codebase & KumoMTA Audit Findings (Rev. 3 + Rev. 4 Verified Evidence)
1. **Multi-Recipient `/api/inject/v1` vs. `http_message_generated` Hook:**
   - KumoMTA runs `http_message_generated(msg)` **once per envelope recipient** inside a single `POST /api/inject/v1` call. Keying Redis dedupe per `(messageId, sha256(recipientLower))` prevents recipient #2..N from self-colliding while enabling 1-RTT `MGET` receipt verification across `recipient_hashes`.
2. **HTTP `5xx` Ambiguity During Multi-Recipient Injection (Rev. 4 Finding 1):**
   - KumoMTA `/api/inject/v1` commits each accepted recipient to the RocksDB spool during request handling (`docs.kumomta.com/userguide/operation/httpinjection`). An HTTP `500`/`502`/`503`/`504`, proxy error, or connection reset does NOT prove zero recipients were spooled before failure.
   - **Rev. 4 Resolution:** Classify **ALL HTTP `5xx`** (as well as timeouts, aborts, connection resets, malformed/truncated responses, and partial `200` responses) conservatively as `MailServerSubmissionError("outcome_unknown")` and **NEVER** delete `mta_submission_dedupe` `in_flight` state on ambiguous errors (details in §10.1 & §11).
3. **Immutable `messageId` Identity via Submission Fingerprint (Rev. 4 Finding 2):**
   - `recipient_hashes` alone cannot detect re-submission of the same `messageId` with mutated `from`, `to`/`cc`/`bcc` roles, `replyTo`, `subject`, `html`, `text`, `headers`, `attachments`, or `tenantId`.
   - **Rev. 4 Resolution:** Persist `submission_fingerprint CHAR(64) NOT NULL` and `tenant_id CHAR(36) NOT NULL` on `mta_submission_dedupe`, compare before returning `deduplicated: true` or taking over stale `in_flight`, and reject mismatches with `MailServerValidationError` without sending or modifying original state (details in §7.1 & §10.2).
4. **Fail-Closed Redis Data-Loss Recovery Sentinel (Rev. 4 Finding 3):**
   - Without a Redis readiness gate, a Redis flush/restart leaves KumoMTA's `SET NX EX` empty, allowing new or retried submissions to bypass recipient-level deduplication before rehydration finishes.
   - **Rev. 4 Resolution:** Enforce sentinel key `mta:kumo:dedupe:ready_epoch` atomically inside both Node `submit()` and KumoMTA's Redis Lua dedupe script (`EVAL`). If absent or Redis is down, both sides fail closed; `rehydrateDedupeCache()` runs single-runner via `system_locks`, rebuilds `accepted` and conservatively marks `in_flight` rows, verifies counts, and writes `ready_epoch` strictly last (details in §10.3).
5. **DKIM Key Transport Security & Credential Separation (Rev. 4 Finding 4):**
   - Reusing `KUMOMTA_WEBHOOK_SECRET` for DKIM private-key reads violates least privilege, and private-network placement alone does not protect DKIM keys in transit.
   - **Rev. 4 Resolution:** Mandate HTTPS/TLS in `NODE_ENV=production` (both `KUMOMTA_BASE_URL` and `/internal/kumomta/config/*`, with optional mTLS header check), split into independent 32-byte+ `KUMOMTA_WEBHOOK_SECRET` vs `KUMOMTA_CONFIG_SECRET` (startup guard rejects equality), add `*_PREVIOUS` rotation support, and gate `GET /internal/kumomta/config/domains/:name` on authoritative `domains` + `domain_dns_records` verification (details in §8.1, §8.3, §9).
6. **Authoritative Tenant Isolation on Platform-Global Tables (Rev. 4 Finding 5):**
   - `SubmitMessageInput` (`mail-server.interface.ts:124–145`) carries `tenantId`, `from`, `sourceIp`, `messageId` (not `domainId` or `ipId`). Platform-global `mta_domains`, `mta_sending_ips`, and `mta_submission_dedupe` must never trust caller-supplied values without authoritative verification.
   - **Rev. 4 Resolution:** Synchronously validate `send_messages.tenant_id`, authoritative `domains` + `domain_dns_records` ownership/sendability, and authoritative `ip_pools` + `ip_addresses` + `send_accounts` + `send.tier_ip_pools` pool exclusivity (zero fallback to another tenant's pool/domain) inside `KumoMtaMailServer.submit()` immediately before `/api/inject/v1` (details in §9.2).
7. **Domain Takeover Race & Stale `mail.ensure-domain` Job Protection (Rev. 4 Finding 6):**
   - Verified in source: `dns-check.service.ts:386–406, 438–453` flips Tenant A's `domains` row to `status = "failed", verifiedAt = null, ownershipVerifiedAt = null` when Tenant B takes over `name`. Two concrete race bugs exist if unguarded:
     - (a) `send.jobs.ts:564` checks `evaluateSendDomainForTenant`, while `send.jobs.ts:880` only re-checks `send_blocklisted_at` before `ms.submit` (`send.jobs.ts:962`) — a delayed Tenant A job could reach `ms.submit` after Tenant B owns `mta_domains`.
     - (b) `mail.jobs.ts:568–599` (`handleEnsureDomainJob`) calls `mailServer.ensureDomain(domain.name, ...)` and `mailServer.setDomainSending(domain.name, "off")` even when `domain.status === "failed"` — a stale Tenant A job could overwrite Tenant B's DKIM key and turn off Tenant B's sending!
   - **Rev. 4 Resolution (100% adapter/state-layer — untouched `send.jobs.ts` and `mail.jobs.ts`):** Store `domain_id`, `owner_tenant_id`, `dkim_key_sha256`, and `config_version` on `mta_domains`; guard `ensureDomain` and `setDomainSending` against authoritative `domains` ownership so stale Tenant A jobs are ignored as safe no-ops; re-validate ownership + key fingerprint in `submit()` AND pass `X-MailReal-Domain-Id` + `X-MailReal-Dkim-Key-Sha256` to KumoMTA Lua for injection-time generation verification (details in §9.3).
8. **Expiration Events & Peer-Only `smtpResponse` Accuracy (Rev. 4 Finding 7):**
   - `mail-server.interface.ts:176` defines `smtpResponse` as `"the receiving server's full answer (FR-API-09)"`. `event.schemas.ts:26–40` is `.strict()` and allows `smtpResponse: ""` (no `.min(1)`), while `send_events` / `LogDetailDto.timeline` (`event.service.ts:827–834`) currently have no separate `reason` column.
   - **Rev. 4 Resolution:** Remove the fabricated `"451 4.4.7 ..."` string completely. Preserve `smtpResponse` ONLY when KumoMTA supplies a real peer SMTP response (`peer_address.addr` present + SMTP code `200..599`, or OOB DSN remote response); for pure local queue expirations, emit `smtpResponse: ""` (never impersonating a remote MTA) and log KumoMTA's internal reason server-side. Document the exact minimal compatible schema extension (`reason?: "queue_expired"`) as a separately approved future follow-up if customer-facing timeline differentiation beyond `bounced (soft)` is wanted, because `event.schemas.ts` and `event.service.ts` are untouched in this task (details in §8.2).
9. **`resultId` Stability, Uniqueness & Missing-Identity Policy (Rev. 4 Finding 8):**
   - `dedupe-key.ts:28, 63–78` hashes `["v1", type, messageIdLower, recipientNorm, resultId]` byte-exact. Every KumoMTA `JsonLogRecord` documents `id`, `nodeid`, `timestamp`, and `num_attempts` (`docs.kumomta.com/reference/log_record`), where `OOB`/`Feedback` carry the incoming DSN/ARF message's unique spool `id`.
   - **Rev. 4 Resolution:** Enforce mandatory non-empty `record.id` and valid `record.timestamp` on every mapped record (if missing, safely ignore — never synthesize `Date.now()` or random UUIDs!), and hash 11 canonical, serialization-stable fields including `nodeid`, `kumoId`, `recipientNorm`, `timestampEpochMs`, `numAttempts`, `smtpCode`, `enhancedCode`, `bounceClass`, and `feedbackType` (details in §8.2).
10. **Deduplication Retention vs. 31-Day & Unbounded `aged` Reconciliation Horizon (Rev. 4 Finding 9):**
    - Verified in source: `email.repository.ts:408–418, 1197–1253` and `send.jobs.ts:1030–1305` reconcile `queued` and expired `sending` messages across **`recent` (0–31 days)** AND **`aged` (> 31 days, unbounded)**, preserving the exact same `messageId: row.id` on Pass 2 re-enqueue; `email.service.ts:49` permits 30-day scheduling; `email.service.ts:58` retains failed jobs for 32 days; `send.jobs.ts:1535` (`cleanupOrphanSendPayloads`) never deletes S3 payloads for `queued`/`sending` rows. A 72h–7d MySQL dedupe TTL CAN cause real duplicate delivery if Pass 2 runs after day 3–7!
    - **Rev. 4 Resolution (100% adapter/state-layer — untouched `send.jobs.ts`):** Decouple durable MySQL retention (`KUMOMTA_MYSQL_DEDUPE_RETENTION_DAYS`, default `35`, range `32..90`) from Redis hot-cache TTL (`KUMOMTA_REDIS_DEDUPE_TTL_HOURS`, default `72`, range `24..168`), AND guard `pruneExpiredSubmissionDedupe()` with a batch status lookup against `send_messages` (`SELECT id, status FROM send_messages WHERE id IN (...)`) so an `accepted` dedupe row is **NEVER** pruned while `send_messages.status IN ('queued', 'sending')` (covering even the unbounded `aged` > 31d horizon!), and `in_flight` rows are never TTL-pruned (details in §7.3 & §10.4).
11. **Preserved Rev. 3 Codebase Alignments:**
    - Nullable DKIM pair/tuple on `mta_domains` for call-ordering safety (`setDomainSending` before `ensureDomain`); `503` if 0 `onDeliveryResults` handlers registered + registration inside `startApiServer()`; exact PascalCase `PLATFORM_GLOBAL_MODELS` names (`"MtaSendingIp"`, `"MtaDomain"`, `"MtaSubmissionDedupe"`); `canonicalIp` IPv6 parity; `error-handler.ts` HTTP status alignment (`400` malformed JSON, `413` > 10mb, `422` Zod failure).

---

## 3. Approved Decisions, Conventions, and Unresolved Prerequisites

### 3.1 Approved Decisions (Locked — Do Not Reopen)
- **Q1 Approved — Option A (equivalent to previously referenced Option 1A — MySQL Durable State + Redis `SET NX EX` Fast Path):**
  - 3 platform-global MySQL tables: `mta_sending_ips`, `mta_domains` (AES-256-GCM encrypted `dkim_private_key_enc`), `mta_submission_dedupe`.
  - Authenticated, read-only internal config endpoints for KumoMTA Lua.
  - Per-recipient atomic Redis `SET NX EX` fast-path deduplication inside KumoMTA `http_message_generated` (gated by `mta:kumo:dedupe:ready_epoch` sentinel).
- **Q2 Approved — Option 2A (`POST /internal/kumomta/events` in `src/apps/api.ts`):**
  - Fail-closed IP/CIDR allowlist (`KUMOMTA_WEBHOOK_ALLOWED_IPS`) + strict trusted-client-IP resolution (default `KUMOMTA_TRUST_PROXY=false` using `req.socket.remoteAddress`; optional `KUMOMTA_TRUST_PROXY=true` gated by `KUMOMTA_TRUSTED_PROXY_IPS`) + timing-safe 32-byte+ Bearer secret (`KUMOMTA_WEBHOOK_SECRET`, with `*_PREVIOUS` rotation) + Nginx/LB public `/internal/*` block + `503` on enqueue failure or 0 handlers.
- **Q3 Approved — Option 3A (Conservative Hard vs. Soft Bounce + Conditional `Expiration`):**
  - Hard Bounce (`bounceType: "hard"`, triggers suppression) strictly for recipient/domain permanent failures (`InvalidRecipient`, `BadDomain`, `InactiveMailbox`, `NoSuchUser`, plus guarded `Uncategorized` `5.1.x`/`550`/`551`/`553` fallback only when no quota/transient/policy/content/rate-limit/connection/expiry condition applies).
  - Soft Bounce (`bounceType: "soft"`, never suppresses) for quota, mailbox-full, policy, content, spam-block, rate-limit, connection, DNS, expiry, `4xx`, and other non-recipient-permanent failures.
  - `Expiration` → `bounced (soft)` **only** when `type === "Expiration"` AND valid UUID `messageId` AND valid individual `recipient`(s) AND valid `id`+`timestamp` are reliably correlated; never fabricate a peer SMTP response in `smtpResponse`.
- **Q4 Approved — Option 4A (Declarative Reference Templates under `infra/kumomta/`):**
  - `init.lua`, `shaping.toml`, `docker-compose.kumomta.yml`, `README.md` — placeholders only, zero real secrets/keys/IPs, explicit Ops review caveats, not a production-readiness claim.
- **Q5 Approved — Existing Worktree Only (No Sibling Worktree):**
  - Intended branch name: `feat/send-KumoMTA` (NOT created in Stage 1).
  - No sibling worktree, no stashing/resetting/modifying user work. At Stage 2 start, verify clean existing worktree, verify current work is merged into `origin/main`, update local `main` against latest `origin/main`, and create `feat/send-KumoMTA` from that updated `main` (stop and report if dirty or unverified).
- **Retention Cleanup Scope (No `worker.ts` Changes Needed):**
  - `src/apps/worker.ts` remains untouched. `pruneExpiredSubmissionDedupe()` runs via a throttled, non-blocking, bounded background sweep inside the adapter (at most once per hour, `<= 200` rows per batch, guarded by `send_messages` status check, detached `.catch()`) AND is exposed as an idempotent method for Ops/CLI invocation.

### 3.2 Remaining Prerequisites (No New Approval Questions)
1. **Explicit Stage 2 Authorization:** Not yet granted.
2. **Pre-Stage-2 Git Base Alignment (Q5):** Currently `feat/workspace-hardening-and-staging-integrations` (`7099a73`) is committed and pushed cleanly, while `origin/main` is still at `2808da8` (PR not yet merged). Before Stage 2 creates `feat/send-KumoMTA`, `origin/main` must reflect the user's intended merged base and the worktree must be verified clean.
3. **External Infrastructure & Approval Blockers (Original Task):**
   - Formal approval of the mail-server choice (`Architecture §20`).
   - Provisioned Egypt-hosted KumoMTA server (`BR-26`) with static sending IPs, outbound port 25 open, PTR records, DNS for `_spf.mailreal.eg` and `bounce.mailreal.app`, and internal TLS/mTLS certificates.
   - Staging spot-checks against the pinned `ghcr.io/kumocorp/kumomta` image (exact `Expiration` / `OOB` / `Feedback` / `Delayed` `JsonLogRecord` fields and `/api/inject/v1` error behavior).

---

## 4. Existing Functionality and Components to Reuse

| Existing Component | Location | How Reused |
|---|---|---|
| `MailServer` interface & error classes | `src/integrations/mail-server/mail-server.interface.ts` | Implement `MailServer`, throw `MailServerValidationError` and `MailServerSubmissionError`. |
| `mailServer` proxy & selector | `src/integrations/mail-server/index.ts` | Wire `MAIL_SERVER_PROVIDER=real` → `KumoMtaMailServer`; keep `FakeMailServer` untouched. |
| AES-256-GCM encryption | `src/core/security/encryption.ts` (`encrypt`, `decrypt`) | Encrypt/decrypt `mta_domains.dkim_private_key_enc` at rest; verify against authoritative `domains.dkim_private_key_enc`. |
| Secret strength & env schema | `src/config/secret-strength.ts`, `src/config/env.ts` (`keyMaterialSecret`) | Validate independent `KUMOMTA_WEBHOOK_SECRET` and `KUMOMTA_CONFIG_SECRET` (`>= 32` decoded bytes, distinct, reject weak/placeholder in prod). |
| Timing-safe Bearer verification | `src/core/monitoring/metrics.routes.ts` (`timingSafeTokenEquals`) | Constant-time SHA-256 + `crypto.timingSafeEqual` verification of active + optional previous Bearer secret. |
| Canonical IPv4/IPv6 formatting | `src/modules/send/ip-pools/ip-pool.schemas.ts` (`canonicalIp` semantics) | Identical IPv4/IPv6 normalization (self-contained pure helper in `kumomta.mapper.ts` so `src/integrations/` never imports `src/modules/`). |
| `system_locks` table pattern | `src/modules/send/send.jobs.ts`, `src/modules/send/ip-pools/ip-pool.repository.ts:440–451` | Single-runner coordination lock (`mta_kumomta_redis_rehydrate`) during multi-instance Redis dedupe cache recovery. |
| Delivery-result queue ingestion | `src/modules/send/events/event.service.ts` (`deliveryResultService.enqueue`), `event.schemas.ts` (`deliveryResultSchema`), `dedupe-key.ts` | Unchanged; invoked through `onDeliveryResults` callback; dedupes on byte-exact `resultId` and applies via unchanged `worker.ts`. |
| IP pool sync & selection | `src/modules/send/ip-pools/{ip-pool.jobs.ts,ip-selection.service.ts,ip-pool.repository.ts}` | Unchanged; drives `setSendingIp`/`getSendingIp` and supplies `sourceIp` on `submit`. |
| Domain provisioning & takeover | `src/modules/mail/mail.jobs.ts#handleEnsureDomainJob`, `src/modules/domains/dns-checks/dns-check.service.ts` | Unchanged; adapter enforces authoritative `domains` ownership checks to neutralize stale jobs. |
| Logger & redaction | `src/core/logger/logger.ts` | Metadata-only logging; extend `LOG_REDACT_PATHS`. |

*Boundary note:* `src/integrations/mail-server/kumomta/*` must NOT import `src/modules/*` (to guarantee `0` circular dependencies). All authoritative MySQL reads (`domains`, `domain_dns_records`, `ip_addresses`, `ip_pools`, `send_accounts`, `platform_settings`, `send_messages`, `system_locks`) execute via parameterized `Prisma.sql` against `src/core/db/client.ts` inside `kumomta.state-store.ts`.

---

## 5. Files / Modules to Create or Modify and Their Responsibilities

### 5.1 New Files
- `src/integrations/mail-server/kumomta/kumomta.types.ts` — KumoMTA `/api/inject/v1` request/response types, `KumoLogRecord` types, `KumoMappedResult`, `KumoMtaConfig`, `KumoMtaAuthorityResolver`, `MailServerNotSupportedError`.
- `src/integrations/mail-server/kumomta/kumomta.mapper.ts` — Pure functions: `canonicalizeIp`, `hashRecipientForDedupe`, `computeSubmissionFingerprint`, `buildKumoInjectionPayload`, `mapKumoLogRecordToDeliveryResults`, `classifyBounce`, `formatPeerSmtpResponse`, `buildKumoResultId`.
- `src/integrations/mail-server/kumomta/kumomta.state-store.ts` — `KumoMtaStateStore` & `KumoMtaAuthorityResolver` interfaces, `PrismaRedisKumoMtaStateStore` (authoritative parameterized MySQL `Prisma.sql` + fail-closed Redis sentinel `mta:kumo:dedupe:ready_epoch` + `MGET` receipt verification + single-runner `rehydrateDedupeCache` + active-message-guarded `pruneExpiredSubmissionDedupe`), and `InMemoryKumoMtaStateStore` for unit tests.
- `src/integrations/mail-server/kumomta/kumomta.mail-server.ts` — `KumoMtaMailServer` implementing Send-side `MailServer` methods (`submit`, `getSubmissionStatus`, `onDeliveryResults`, `setSendingIp`, `getSendingIp`, `ensureDomain`, `setDomainSending`, `removeDomain`) + `ingestLogRecords(payload)` (failing closed if 0 handlers registered) + `readDomainConfig(name)` (with authoritative `domains` verification gate) + `readSendingIpConfig(address)` + `rehydrateDedupeCache()` + `getDedupeReadinessStatus()` + `MailServerNotSupportedError` on out-of-scope methods.
- `src/modules/send/events/kumomta-ingest.schemas.ts` — Zod schemas for `POST /internal/kumomta/events` (single object or 1..500 batch) and internal config route params (`:name`, `:address`).
- `src/modules/send/events/kumomta-ingest.routes.ts` — Factory `createKumomtaIngestRoutes(...)` mounting:
  - `POST /kumomta/events` (IP/CIDR + `KUMOMTA_WEBHOOK_SECRET` / `*_PREVIOUS`)
  - `GET /kumomta/config/domains/:name` (IP/CIDR + prod TLS/optional mTLS + `KUMOMTA_CONFIG_SECRET` / `*_PREVIOUS` + `Cache-Control: no-store, private`)
  - `GET /kumomta/config/sending-ips/:address` (IP/CIDR + prod TLS/optional mTLS + `KUMOMTA_CONFIG_SECRET` / `*_PREVIOUS` + `Cache-Control: no-store, private`)
- `prisma/migrations/<timestamp>_mta_kumomta_state/migration.sql` — Additive migration for `mta_sending_ips`, `mta_domains`, `mta_submission_dedupe` (prepared only in Stage 2).
- `infra/kumomta/init.lua`, `infra/kumomta/shaping.toml`, `infra/kumomta/docker-compose.kumomta.yml`, `infra/kumomta/README.md` — Declarative reference KumoMTA templates (zero real secrets; explicit Ops caveats).
- Tests:
  - `src/integrations/mail-server/kumomta/kumomta.mapper.test.ts`
  - `src/integrations/mail-server/kumomta/kumomta.mail-server.test.ts`
  - `src/modules/send/events/kumomta-ingest.routes.test.ts`

### 5.2 Modified Files
- `src/integrations/mail-server/index.ts` — Wire `MAIL_SERVER_PROVIDER=real` → `KumoMtaMailServer`; keep `FakeMailServer` untouched and refused in production; export KumoMTA adapter, error, and mapper helpers.
- `src/config/env.ts` & `.env.example` — Add production guard for `MAIL_SERVER_PROVIDER=fake` and add validated `KUMOMTA_*` env vars (`KUMOMTA_BASE_URL`, `KUMOMTA_AUTH_USER`, `KUMOMTA_AUTH_PASSWORD`, `KUMOMTA_WEBHOOK_SECRET`, `KUMOMTA_WEBHOOK_SECRET_PREVIOUS`, `KUMOMTA_CONFIG_SECRET`, `KUMOMTA_CONFIG_SECRET_PREVIOUS`, `KUMOMTA_WEBHOOK_ALLOWED_IPS`, `KUMOMTA_TRUST_PROXY`, `KUMOMTA_TRUSTED_PROXY_IPS`, `KUMOMTA_CONFIG_REQUIRE_MTLS`, `KUMOMTA_REDIS_DEDUPE_TTL_HOURS`, `KUMOMTA_MYSQL_DEDUPE_RETENTION_DAYS`, `KUMOMTA_REQUEST_TIMEOUT_MS`).
- `src/core/logger/logger.ts` — Add `text_body`, `html_body`, `key_data`, `dkimPrivateKey`, `dkim_private_key_enc`, `kumoPassword`, `KUMOMTA_CONFIG_SECRET`, `KUMOMTA_WEBHOOK_SECRET` (and nested paths) to `LOG_REDACT_PATHS`.
- `src/apps/api.ts` — Mount `/internal` router (`kumomtaIngestRoutes`) and register `mailServer.onDeliveryResults(deliveryResultService.enqueue)` inside `startApiServer()` (avoiding test-time mutation of `fakeMailServer.calls`).
- `src/modules/send/index.ts` — Export `createKumomtaIngestRoutes` / `kumomtaIngestRoutes`.
- `prisma/schema/send.prisma`, `src/core/db/tenant-scope.ts` (add `"MtaSendingIp"`, `"MtaDomain"`, `"MtaSubmissionDedupe"` to `PLATFORM_GLOBAL_MODELS`), and `prisma/README.md`.
- **Untouched:** `src/modules/send/send.jobs.ts`, `src/integrations/mail-server/fake.mail-server.ts`, `src/modules/send/events/event.service.ts`, `src/modules/send/events/event.schemas.ts`, `src/modules/send/ip-pools/*`, `src/apps/worker.ts`, `src/modules/mail/mail.jobs.ts`.

---

## 6. Integrations and Dependencies

- **Zero new npm dependencies.** Uses Node 22 native `fetch` (`AbortSignal`), `node:http`, `node:tls`, `node:crypto`, `node:net` (`net.isIP`, `net.BlockList`), `zod`, existing Prisma `db`, and existing `redisConnection`.
- **Acyclic Module Boundaries (`npm run check:circular` = 0 cycles):**
  - `src/integrations/mail-server/kumomta/*` imports only `src/config/*`, `src/core/*`, and `../mail-server.interface.js` (zero imports from `src/modules/*`).
  - `src/modules/send/events/kumomta-ingest.*` imports `src/integrations/mail-server/index.js` and `src/core/*`.
  - `src/apps/api.ts` composes routes and wires `mailServer.onDeliveryResults(deliveryResultService.enqueue)` in `startApiServer()`.

---

## 7. Database and Prisma Schema Changes (Option A / 1A — Prepared Only in Stage 2)

### 7.1 Prisma Models & Hand-Written Constraints
All 3 approved platform-global models (`PLATFORM_GLOBAL_MODELS`: `"MtaSendingIp"`, `"MtaDomain"`, `"MtaSubmissionDedupe"`), with zero SQL FKs to partitioned `send_messages`:

1. **`MtaSendingIp` (`@@map("mta_sending_ips")`)**
   - `address VARCHAR(45) PRIMARY KEY` (canonical IPv4/IPv6 via `canonicalIp`)
   - `pool_id CHAR(36) NOT NULL`
   - `pool_kind ENUM('send_trial','send_trusted','dedicated','workspace','personal') NOT NULL`
   - `enabled TINYINT(1) NOT NULL`
   - `version BIGINT UNSIGNED NOT NULL`
   - `updated_at DATETIME(3) NOT NULL DEFAULT CURRENT_TIMESTAMP(3)`
   - Hand-written CHECK: `CONSTRAINT mta_sending_ips_version_pos_chk CHECK (version >= 1)`

2. **`MtaDomain` (`@@map("mta_domains")`)**
   - `name VARCHAR(253) PRIMARY KEY` (canonical lowercase domain name)
   - `domain_id CHAR(36) NULL` (authoritative `domains.id` of the active owner; protects against domain takeover races)
   - `owner_tenant_id CHAR(36) NULL` (authoritative `domains.tenant_id` of the active owner)
   - `dkim_selector VARCHAR(63) NULL`
   - `dkim_private_key_enc TEXT NULL` (AES-256-GCM versioned ciphertext via `encrypt()`; never plaintext)
   - `dkim_key_sha256 CHAR(64) NULL` (SHA-256 lowercase hex of decrypted private key PEM; enables ownership-generation matching without extra decryption)
   - `sending_state ENUM('on','off') NOT NULL DEFAULT 'off'`
   - `config_version BIGINT UNSIGNED NOT NULL DEFAULT 1` (monotonic generation counter incremented on every write)
   - `updated_at DATETIME(3) NOT NULL DEFAULT CURRENT_TIMESTAMP(3)`
   - Hand-written CHECKs:
     - `CONSTRAINT mta_domains_dkim_tuple_chk CHECK ((dkim_selector IS NULL) = (dkim_private_key_enc IS NULL) AND (dkim_selector IS NULL) = (dkim_key_sha256 IS NULL))`
     - `CONSTRAINT mta_domains_owner_pair_chk CHECK ((domain_id IS NULL) = (owner_tenant_id IS NULL))`
     - `CONSTRAINT mta_domains_version_pos_chk CHECK (config_version >= 1)`

3. **`MtaSubmissionDedupe` (`@@map("mta_submission_dedupe")`)**
   - `message_id CHAR(36) PRIMARY KEY`
   - `tenant_id CHAR(36) NOT NULL` (authoritative owning tenant ID)
   - `submission_fingerprint CHAR(64) NOT NULL` (SHA-256 lowercase hex over canonical normalized submission payload; prevents `messageId` reuse with different submission data)
   - `status ENUM('in_flight','accepted') NOT NULL`
   - `attempt_token CHAR(36) NOT NULL`
   - `recipient_hashes JSON NOT NULL` (sorted array of 64-char SHA-256 hex digests of normalized envelope recipients — zero PII; enables per-recipient `MGET` receipt verification and rehydration)
   - `smtp_response VARCHAR(1000) NULL`
   - `expires_at DATETIME(3) NOT NULL`
   - `created_at DATETIME(3) NOT NULL DEFAULT CURRENT_TIMESTAMP(3)`
   - `updated_at DATETIME(3) NOT NULL DEFAULT CURRENT_TIMESTAMP(3)`
   - Indexes:
     - `INDEX mta_submission_dedupe_expires_at_idx (expires_at)`
     - `INDEX mta_submission_dedupe_status_updated_idx (status, updated_at)`
   - Hand-written CHECKs:
     - `CONSTRAINT mta_submission_dedupe_accepted_resp_chk CHECK (status <> 'accepted' OR smtp_response IS NOT NULL)`
     - `CONSTRAINT mta_submission_dedupe_expiry_after_create_chk CHECK (expires_at > created_at)`
     - `CONSTRAINT mta_submission_dedupe_rcpt_hashes_chk CHECK (JSON_TYPE(recipient_hashes) = 'ARRAY' AND JSON_LENGTH(recipient_hashes) >= 1)`
     - `CONSTRAINT mta_submission_dedupe_fingerprint_len_chk CHECK (CHAR_LENGTH(submission_fingerprint) = 64)`

### 7.2 Raw SQL & Stage 2 Migration Discipline
- `PrismaRedisKumoMtaStateStore` uses parameterized `Prisma.sql` queries so Stage 2 typechecking/unit tests do not block on gated `prisma generate`.
- Stage 2 prepares source files only (`prisma/schema/send.prisma`, migration SQL, `prisma/README.md`) and validates with `npx prisma validate`. Applying the migration and running `prisma generate` require a separately approved Pre-PR Verification Gate.

### 7.3 Retention & Active-Message-Guarded Cleanup (`mta_submission_dedupe` — Finding 9)
- **Durable MySQL retention (`KUMOMTA_MYSQL_DEDUPE_RETENTION_DAYS`):** Default **35 days**, validated **`32..90`** days — strictly exceeding both the 24-hour task requirement, `send.jobs.ts`'s 31-day `recent` reconciler window (`email.repository.ts:408–418`), and `SEND_DELIVERY_REMOVE_ON_FAIL` (32 days, `email.service.ts:58`).
- **Redis fast-path TTL (`KUMOMTA_REDIS_DEDUPE_TTL_HOURS`):** Default **72 hours**, validated **`24..168`** hours — keeps Redis memory bounded while MySQL remains the authoritative `accepted` lookup for the entire 35+ day window.
- **Active-Message Pruning Guard (covers unbounded `aged` > 31-day reconciler too!):**
  `pruneExpiredSubmissionDedupe(batchSize = 200)` executes in 3 safe steps:
  1. Select up to `batchSize` candidate `message_id`s where `status = 'accepted' AND expires_at < DATE_SUB(UTC_TIMESTAMP(3), INTERVAL 1 HOUR)` ordered by `expires_at ASC` (`in_flight` rows are **NEVER** TTL-pruned; stale `in_flight` rows `> 24h` emit a warning/alert `kumomta_inflight_dedupe_stale`).
  2. Batch-query `SELECT id, status FROM send_messages WHERE id IN (...)` (matching the proven pattern in `email.repository.ts:1321–1339`).
  3. Filter OUT any `message_id` whose `send_messages.status` is `'queued'` or `'sending'`, and delete ONLY the remaining terminal (or retention-deleted) `message_id`s with `DELETE FROM mta_submission_dedupe WHERE message_id IN (...) AND status = 'accepted' AND expires_at < DATE_SUB(UTC_TIMESTAMP(3), INTERVAL 1 HOUR)`.
- Triggered opportunistically at most once per hour (in-process throttled, detached `.catch()`, never delaying `submit()`), and exposed for standalone Ops invocation — keeping `src/apps/worker.ts` and `src/modules/send/send.jobs.ts` untouched.

---

## 8. API Endpoints and Validation Changes

### 8.1 Trusted Client IP Resolution, TLS Enforcement & Scoped Auth Pipeline (All `/internal/kumomta/*` Routes)
Every `/internal/kumomta/*` route executes this exact fail-closed middleware pipeline before any handler runs:

1. **Trusted Client IP Extraction (`resolveInternalClientIp(req)`):**
   - Reads immediate TCP peer `req.socket.remoteAddress`, stripping IPv4-mapped IPv6 prefix (`::ffff:`). Missing or invalid IP (`net.isIP(peerIp) === 0`) → `403 FORBIDDEN`.
   - **Default (`KUMOMTA_TRUST_PROXY=false`):** Ignores `X-Forwarded-For` completely (`clientIp = peerIp`). Spoofed `X-Forwarded-For` headers have zero effect.
   - **Trusted proxy mode (`KUMOMTA_TRUST_PROXY=true`):** Requires valid non-empty `KUMOMTA_TRUSTED_PROXY_IPS` (enforced at boot in `env.ts`). Rejects (`403`) if `peerIp` is not in `KUMOMTA_TRUSTED_PROXY_IPS`; otherwise walks comma-separated `X-Forwarded-For` from **right to left** skipping trusted proxy hops and picks the first non-proxy valid IP (never trusting client-controllable leftmost values). Missing/malformed header → `403`.
2. **IP/CIDR Allowlist (`KUMOMTA_WEBHOOK_ALLOWED_IPS`):**
   - Parsed once at startup into `net.BlockList` (supports IPv4, IPv6, CIDR; defaults to `127.0.0.1,::1`; fails boot if empty/malformed when `MAIL_SERVER_PROVIDER=real`). Non-matching `clientIp` → **`403 FORBIDDEN`**.
3. **Production Encrypted Transport Enforcement (Config Endpoints — Finding 4):**
   - On `GET /internal/kumomta/config/*` when `NODE_ENV=production`:
     - Require HTTPS/TLS: either immediate TLS socket (`(req.socket as TLSSocket).encrypted === true`) OR (`KUMOMTA_TRUST_PROXY=true`, `peerIp` verified in `KUMOMTA_TRUSTED_PROXY_IPS`, AND `X-Forwarded-Proto === "https"`). Plain HTTP is rejected with **`403 FORBIDDEN`**.
     - When `KUMOMTA_CONFIG_REQUIRE_MTLS=true`: additionally require verified client certificate (`(req.socket as TLSSocket).authorized === true` for native mTLS, or trusted-proxy-injected `X-Client-Cert-Verify: SUCCESS` header when `KUMOMTA_TRUST_PROXY=true` — stripped/overwritten by Nginx so clients cannot spoof it). Missing/unverified client cert → **`403 FORBIDDEN`**.
4. **Scoped Timing-Safe Bearer Secret Verification with Zero-Downtime Rotation (Finding 4):**
   - `POST /internal/kumomta/events` accepts **ONLY** `KUMOMTA_WEBHOOK_SECRET` (or optional `KUMOMTA_WEBHOOK_SECRET_PREVIOUS`).
   - `GET /internal/kumomta/config/*` accepts **ONLY** `KUMOMTA_CONFIG_SECRET` (or optional `KUMOMTA_CONFIG_SECRET_PREVIOUS`).
   - `env.ts` forbids `KUMOMTA_CONFIG_SECRET === KUMOMTA_WEBHOOK_SECRET` (and cross-equality with `*_PREVIOUS`).
   - If the route's primary secret is unconfigured (`< 32` decoded bytes) → fail closed **`503 SERVICE_UNAVAILABLE`** (and fails boot when `MAIL_SERVER_PROVIDER=real`).
   - Missing, malformed, or wrong-scope Bearer token → **`401 UNAUTHORIZED`** (verified via `timingSafeTokenEquals`, evaluating both active and previous tokens in constant time without short-circuiting).
5. **Edge Reverse-Proxy Prerequisite (Ops):** External Nginx/LB MUST block `/internal/*` (`location ^~ /internal/ { return 404; }`). Internal proxy serving `/internal/kumomta/*` must disable `Authorization` header logging and response-body logging.

### 8.2 `POST /internal/kumomta/events` — Payload Contract, Mapping Table, `Expiration` Accuracy & `resultId` Spec
- **Request Body:** Single KumoMTA JSON `LogRecord` object OR array of `1..500` objects (Zod-validated via `validate({ body })`; `.passthrough()` on individual records so KumoMTA optional diagnostic fields never break ingestion, while strictly enforcing object structure, non-empty `type`, and batch size `1..500`).
- **KumoMTA `RecordType` Mapping Table (Approved Q3 — Option 3A + Findings 7 & 8):**

| KumoMTA `type` | Mapped `DeliveryResult.type` | `bounceType` | Correlation, `smtpResponse`, & Identity Requirements |
|---|---|---|---|
| `Delivery` | `delivered` | *(omitted)* | Requires non-empty `id`, valid `timestamp`, valid UUID `messageId`, valid `recipient`(s). Preserves peer `smtpResponse`. |
| `Bounce` | `bounced` | `"hard"` or `"soft"` | Same identity/correlation checks. Preserves peer `smtpResponse`. |
| `OOB` | `bounced` | `"hard"` or `"soft"` | Same identity/correlation checks (also extracts `messageId` from VERP `sender` `b+<uuid>@bounce.<domain>`). Preserves remote DSN `smtpResponse`. |
| `TransientFailure` | `delivery_delayed` | *(omitted)* | Non-terminal retryable failure. Preserves peer `smtpResponse` (or `""` if local connect failure without peer SMTP reply). |
| `Delayed` | `delivery_delayed` | *(omitted)* | Non-terminal queue-delay notice. Preserves peer `smtpResponse` if present, else `""`. |
| `Feedback` | `complained` | *(omitted)* | ARF complaint; correlates `messageId` via `meta`/`headers`/`Message-ID`/VERP and recipient via `feedback_report.original_rcpt_to` or `recipient`. Never fabricates a remote SMTP code; emits `""` (or peer `response` if present) and logs ARF metadata server-side. |
| `Expiration` | `bounced` *(conditional)* | `"soft"` **(always soft, never hard)** | Mapped **ONLY** when `type === "Expiration"` (terminal spool expiry) **AND** non-empty `id` **AND** valid `timestamp` **AND** valid UUID `messageId` **AND** valid individual `recipient`(s). **Peer-only `smtpResponse`:** preserves peer SMTP response ONLY if KumoMTA provides a real peer reply (`peer_address.addr` present + `response.code` `400..599`); otherwise emits **`smtpResponse: ""`** (NEVER fabricates a fake `"451 4.4.7 ..."` SMTP response!). Logs KumoMTA's internal expiration diagnostic server-side (`kumomta_expiration_mapped`). If correlation/identity fails → safely `ignored`. |
| `Reception`, `AdminBounce`, `Rejection`, unknown | *(ignored)* | — | Counted in `ignored`; never enqueued. |

- **Expiration Timeline Compatibility Note (Finding 7 — Untouched Files Boundary):**
  - `event.schemas.ts:26–40` (`deliveryResultSchema`) uses `.strict()` with `smtpResponse: z.string().max(65_535)` (allowing `""`) and rejects unknown properties; `send_events` and `LogDetailDto.timeline` (`event.service.ts:827–834`) currently carry `{ id, type, recipient, bounceType, smtpResponse, occurredAt }` with no `reason` column.
  - Within Stage 2 (where `event.schemas.ts` and `event.service.ts` are untouched), `kumomta.mapper.ts` returns `{ result: DeliveryResult; diagnostic: { source: "peer_smtp" | "mta_queue_expiration" | "arf_feedback" | "mta_local"; internalReason?: string } }` so the adapter preserves the exact structured distinction internally and in server logs while emitting a strictly valid `DeliveryResult` with `smtpResponse: ""` (zero fabricated remote SMTP reply) on local queue expirations.
  - **Smallest compatible structured extension (flagged as a separately approved future follow-up — NOT part of Stage 2):** Add optional `reason?: "queue_expired" | "arf_complaint"` (and/or `smtpResponseSource?: "peer" | "internal"`) to `DeliveryResult` (`mail-server.interface.ts`), `deliveryResultSchema` (`event.schemas.ts`), nullable `reason VARCHAR(64) NULL` on `send_events`, and `LogDetailDto.timeline` (`event.service.ts` + `event.repository.ts`). Explicitly affects untouched `event.schemas.ts` and `event.service.ts`, so it is NOT implemented in Stage 2 unless separately approved.

- **Conservative `bounce_classification` → `hard` vs `soft` (Approved Q3 — Option 3A):**
  - **Hard (`bounceType: "hard"`, triggers suppression):** `InvalidRecipient`, `BadDomain`, `InactiveMailbox`, `NoSuchUser`.
  - **Soft (`bounceType: "soft"`, never suppresses):** `QuotaIssues`, `MailboxFull`, `RateLimited`, `TransientFailure`, `NoAnswerFromHost`, `BadConnection`, `DNSFailure`, `MessageExpired`, `AutoReply`, `Greylisting`, `TooManyConnections`, `SpamBlock`, `SpamContent`, `ContentRelated`, `PolicyRelated`, `ProhibitedAttachment`, `VirusDetected`, `AuthFailure`, `RelayDenied`, `RelayingDenied`, `ProtocolErrors`, `BadConfiguration`, `InvalidSender`, `AdminBounce`, `RoutingErrors`, plus any `4xx` SMTP response.
  - **`Uncategorized` / missing classification fallback:** `"hard"` **only** when enhanced code is `5.1.x` OR SMTP code is in `{550, 551, 553}` AND response text does not match quota/mailbox-full/policy/spam/rate-limit/temporary patterns (`5.2.2`, `quota`, `mailbox full`, `over quota`, `policy`, `spam`, `blocklist`, `rate limit`, `try again`); otherwise `"soft"`.

- **Deterministic, Serialization-Stable `resultId` Spec & Missing-Identity Policy (Finding 8):**
  - **Mandatory Identity Gate:** Every mappable record MUST have:
    1. Non-empty string `record.id` (`record.id.trim().length > 0`), AND
    2. Valid finite `record.timestamp` (Unix epoch seconds/ms number `> 0` OR parseable ISO-8601 date string yielding valid `Date`).
    - If either is missing or invalid: **do NOT synthesize `Date.now()`, `Math.random()`, or a random UUID** (which would break replay idempotency). Skip the record, increment `ignored`, and log `kumomta_log_record_missing_identity` (metadata-only: `type`, `hasId`, `hasTimestamp`).
  - **Canonical `resultId` Formula (`kumo:v1:<64-char-sha256-hex>` = 72 ASCII chars, fits `1..255`, byte-exact):**
    ```ts
    const components = [
      "kumo-event-v1",
      record.type,                                                      // exact KumoMTA RecordType
      (record.nodeid ?? "").trim().toLowerCase(),                       // cluster node UUID
      record.id.trim(),                                                 // KumoMTA spool ID (outbound or inbound OOB/FBL)
      recipientNorm,                                                    // normalized individual recipient (fan-out safe)
      String(occurredAt.getTime()),                                     // canonical UTC epoch ms (epoch/ISO invariant)
      Number.isInteger(record.num_attempts) ? String(record.num_attempts) : "", // delivery attempt counter
      typeof record.response?.code === "number" ? String(record.response.code) : "",
      canonicalEnhancedCode(record.response?.enhanced_code),            // "class.subject.detail" or ""
      (record.bounce_classification ?? "").trim(),
      record.type === "Feedback" ? (record.feedback_report?.feedback_type ?? "").trim().toLowerCase() : "",
    ];
    const resultId = `kumo:v1:${sha256Hex(JSON.stringify(components))}`;
    ```
  - **Properties:** Replay-identical across JSON key reordering or timestamp format differences; distinct per recipient on multi-recipient records; distinct per retry attempt (`num_attempts` + `timestampEpochMs`); distinct per incoming `OOB`/`Feedback` DSN/ARF report (unique inbound spool `id` + `nodeid`); integrates directly with `dedupe-key.ts:63–78` (`["v1", type, messageIdLower, recipientNorm, resultId]`).

- **Exact HTTP Response Semantics (Aligned with `error-handler.ts`):**
  | HTTP Status | Code | When Returned |
  |---|---|---|
  | `200 OK` | — | `{ received, enqueued, ignored }` — all valid Send records accepted by registered `onDeliveryResults` handler(s). |
  | `400 Bad Request` | `VALIDATION_FAILED` | Malformed JSON syntax rejected by `express.json()` (`error-handler.ts:139–145`). |
  | `401 Unauthorized` | `UNAUTHORIZED` | Missing/invalid/wrong-scope Bearer token. |
  | `403 Forbidden` | `FORBIDDEN` | Caller IP outside `KUMOMTA_WEBHOOK_ALLOWED_IPS`, unverified proxy peer, or non-TLS/unverified-mTLS request to config endpoints in production. |
  | `413 Payload Too Large` | `PAYLOAD_TOO_LARGE` | Request body exceeds `10mb` parser limit. |
  | `422 Unprocessable Entity` | `VALIDATION_FAILED` | Valid JSON failing Zod schema (non-object, empty array, batch `> 500`, missing `type`). |
  | `503 Service Unavailable` | `SERVICE_UNAVAILABLE` | `onDeliveryResults` handler threw (e.g., Redis down), OR 0 handlers registered, OR route secret unconfigured — KumoMTA retains batch and retries. |

### 8.3 Internal Read-Only Config Endpoints (Option A — IP + Prod TLS/mTLS + Scoped `KUMOMTA_CONFIG_SECRET`, `Cache-Control: no-store, private`)
- **`GET /internal/kumomta/config/domains/:name`:**
  - Queries `mta_domains` AND verifies against authoritative `domains` + `domain_dns_records` that `mta_domains.sending_state = 'on'`, `domain_id`/`owner_tenant_id`/`dkim_selector`/`dkim_private_key_enc`/`dkim_key_sha256` are non-null, AND the authoritative `domains` row for `(id = mta_domains.domain_id, tenant_id = mta_domains.owner_tenant_id, name = :name)` is currently `purpose IN ('send','both')`, `status IN ('verified','degraded')`, `verified_at IS NOT NULL`, `send_blocklisted_at IS NULL`, `SPF = 'ok'`, `DKIM = 'ok'`, and `domains.dkim_selector = mta_domains.dkim_selector`.
  - Only if ALL checks pass does it decrypt `dkim_private_key_enc` and return `200 { name, domainId, dkimSelector, dkimPrivateKey, dkimKeySha256, configVersion, sending: "on" }`.
  - If any check fails (unrelated, unverified, failed, released, blocklisted, or sending `off`) → **`404 NOT_FOUND`** (never decrypts or transmits the key!).
- **`GET /internal/kumomta/config/sending-ips/:address`:**
  - Canonicalizes `:address` via `canonicalIp`; returns `200 { address, poolId, poolKind, enabled, version }` | `404 NOT_FOUND` | `401` | `403` | `422` | `503`.

---

## 9. Authentication, Authorization, Security, Tenant Isolation & Domain Takeover

### 9.1 Startup Env Guards & Secret Management (`src/config/env.ts`)
- Reject `MAIL_SERVER_PROVIDER=fake` when `NODE_ENV=production` (matching `mail-server/index.ts`).
- When `MAIL_SERVER_PROVIDER=real`:
  - `KUMOMTA_BASE_URL`: valid URL (`http:`/`https:` in dev/test; **strictly `https:` in `NODE_ENV=production`**).
  - `KUMOMTA_WEBHOOK_SECRET` and `KUMOMTA_CONFIG_SECRET`: BOTH required, each `>= 32` decoded bytes, rejected if placeholder/low-entropy in prod, and **MUST NOT be equal** (`KUMOMTA_CONFIG_SECRET !== KUMOMTA_WEBHOOK_SECRET`).
  - Optional `KUMOMTA_WEBHOOK_SECRET_PREVIOUS` and `KUMOMTA_CONFIG_SECRET_PREVIOUS`: when set, each `>= 32` decoded bytes, rejected if weak in prod, never equal to the opposite role's active or previous secret.
  - `KUMOMTA_WEBHOOK_ALLOWED_IPS`: required non-empty valid IP/CIDR list.
  - `KUMOMTA_TRUST_PROXY` (`false` default): if `true`, requires non-empty valid `KUMOMTA_TRUSTED_PROXY_IPS`.
  - `KUMOMTA_CONFIG_REQUIRE_MTLS` (`false` default): optional mTLS enforcement toggle for production config endpoints.
  - Paired `KUMOMTA_AUTH_USER` + `KUMOMTA_AUTH_PASSWORD` (if either is set, both required; rejected if weak in prod).
  - `KUMOMTA_REDIS_DEDUPE_TTL_HOURS` (`24..168`, default `72`), `KUMOMTA_MYSQL_DEDUPE_RETENTION_DAYS` (`32..90`, default `35`), `KUMOMTA_REQUEST_TIMEOUT_MS` (`1000..60000`, default `15000`).
- **Zero Body / Attachment / Secret Logging:** Metadata-only logging in `submit`, `ensureDomain`, `readDomainConfig`, and `ingestLogRecords`; `LOG_REDACT_PATHS` extended with `text_body`, `html_body`, `key_data`, `dkimPrivateKey`, `dkim_private_key_enc`, `kumoPassword`, `KUMOMTA_CONFIG_SECRET`, `KUMOMTA_WEBHOOK_SECRET`.
- **Header Spoofing Prevention:** Strip `PROHIBITED_CUSTOM_HEADERS` and all `x-mailreal-*` headers from customer `input.headers` before writing authoritative `Message-ID`, `X-MailReal-Message-Id`, `X-MailReal-Tenant-Id`, `X-MailReal-Source-Ip`, `X-MailReal-Pool-Kind`, `X-MailReal-Pool-Id`, `X-MailReal-Domain-Id`, `X-MailReal-Dkim-Key-Sha256`.

### 9.2 Authoritative Tenant Isolation Validation Sequence (Finding 5)
Platform-global tables (`mta_sending_ips`, `mta_domains`, `mta_submission_dedupe`) are **never** trusted as standalone authorization sources. Authoritative ownership lives in `domains.tenant_id`, `ip_pools.tenant_id` / `ip_pools.kind` + `send_accounts.tier` + `platform_settings` (`send.tier_ip_pools`), and `send_messages.tenant_id`.

Immediately before `INSERT IGNORE` and `/api/inject/v1`, `KumoMtaMailServer.submit(input)` runs this synchronous authoritative sequence via `KumoMtaAuthorityResolver`:
1. **Message Ownership Check:** Query `send_messages` by `id = input.messageId`. If a row exists and `tenant_id !== input.tenantId` → throw `MailServerValidationError("Cross-tenant messageId mismatch")`.
2. **Domain Ownership & Sendability Check:** Query `domains` + `domain_dns_records` (`SPF`, `DKIM`) strictly scoped by `WHERE d.tenant_id = input.tenantId AND d.name = fromDomain AND d.purpose IN ('send','both')` (mirroring `domains.public.ts:154–185, 251–271`):
   - Missing row, `verified_at IS NULL`, `status NOT IN ('verified','degraded')`, `SPF !== 'ok'`, or `DKIM !== 'ok'` → throw **`MailServerSubmissionError("permanent_rejected", "SEND_DOMAIN_NOT_VERIFIED")`** (never falls back to another tenant's domain!).
   - `send_blocklisted_at IS NOT NULL` → throw **`MailServerSubmissionError("transient_not_accepted", "SEND_DOMAIN_BLOCKLISTED")`**.
   - Check `mta_domains` for `fromDomain`: require `owner_tenant_id === input.tenantId`, `domain_id === domain.id`, `sending_state === 'on'`, `dkim_selector === domain.dkim_selector`, and `dkim_key_sha256 === sha256(decrypt(domain.dkim_private_key_enc))`. If unprovisioned, `off`, or stale → throw **`MailServerSubmissionError("transient_not_accepted", ...)`**.
3. **Sending IP & Pool Authorization Check:** Canonicalize `input.sourceIp` via `canonicalIp` (missing/invalid → `MailServerValidationError`).
   - Resolve the tenant's **exact authorized Send pool** directly from MySQL (mirroring `ip-selection.service.ts:124–139`):
     - If `ip_pools` has a `kind = 'dedicated'` row with `tenant_id = input.tenantId`, that dedicated pool is **exclusive** (zero fallback to any shared pool).
     - Otherwise read `send_accounts.tier` for `input.tenantId` and `platform_settings` `send.tier_ip_pools`, resolving the exact shared pool (`send_trial` or `send_trusted`). Missing account/tier/pool → fail closed `transient_not_accepted`.
   - Query `ip_addresses JOIN ip_pools` for `address = canonicalSourceIp` and verify ALL of:
     - `ip_addresses.pool_id === authorizedPool.id` (blocks cross-tenant dedicated IPs, wrong-tier shared IPs, and `workspace`/`personal` IPs!).
     - `ip_pools.kind IN ('send_trial','send_trusted','dedicated')`.
     - `ip_addresses.status IN ('warming','active')`, `ip_addresses.blocklisted = 0`, and `ip_addresses.confirmed_configuration_version = ip_addresses.configuration_version`.
   - Verify `mta_sending_ips` for `canonicalSourceIp`: exists, `enabled === true`, `pool_id === authorizedPool.id`, `pool_kind === authorizedPool.kind`, and `version === ip_addresses.confirmed_configuration_version`.
   - Any missing, stale, disabled, blocklisted, reassigned, or mismatched IP → fail closed with **`MailServerSubmissionError("transient_not_accepted", ...)`** (zero email sent, `send.jobs.ts` refunds IP reservation and retries with a freshly picked valid IP; never falls back to another tenant's IP pool!).

### 9.3 Domain Takeover & In-Flight Submission Defense (Finding 6)
Scenario: Tenant A owns verified `example.com` → message queued → `dns-check.service.ts:386–406, 438–453` releases Tenant A (`status = "failed", verifiedAt = null, ownershipVerifiedAt = null`) → Tenant B verifies `example.com` → delayed Tenant A job or stale `mail.ensure-domain` job executes.

1. **Pre-Submit Ownership & Generation Revalidation (`submit`):** Step 2 of §9.2 re-checks `domains` (`tenant_id = Tenant A`, verified, SPF/DKIM ok) AND matches `mta_domains.owner_tenant_id`, `domain_id`, and `dkim_key_sha256`. Tenant A's delayed job is rejected with `permanent_rejected` (`SEND_DOMAIN_NOT_VERIFIED`) — impossible to use Tenant B's DKIM key.
2. **Injection-Time Generation Check in KumoMTA Lua (`http_message_generated`):** Node passes `X-MailReal-Domain-Id` and `X-MailReal-Dkim-Key-Sha256` (stripped by Lua before SMTP transmission). KumoMTA compares them against the domain config from `GET /internal/kumomta/config/domains/:name` (forcing one cache bypass if cached generation is stale); mismatch rejects with `421 4.7.0 MAILREAL_DOMAIN_GENERATION_MISMATCH` before signing or spooling.
3. **Stale Provisioning Job Protection (`ensureDomain` & `setDomainSending`):**
   - `ensureDomain(name, dkimSelector, dkimPrivateKey)` queries authoritative `domains` for the currently owned row of `name` (`ownership_verified_at IS NOT NULL OR verified_at IS NOT NULL`). It writes `mta_domains` (updating `domain_id`, `owner_tenant_id`, `dkim_selector`, `dkim_private_key_enc`, `dkim_key_sha256`, `config_version = config_version + 1`) **only** when `(dkimSelector, sha256(dkimPrivateKey))` matches that authoritative owner. A stale `mail.ensure-domain` job (`mail.jobs.ts:568–599`) for Tenant A's failed `domainId` is safely ignored (`kumomta_ensure_domain_stale_ignored`) and cannot overwrite Tenant B's DKIM key.
   - `setDomainSending(name, "off")` checks whether authoritative `domains` + `domain_dns_records` currently has an active verified sendable owner for `name` (`status IN ('verified','degraded')`, `verified_at IS NOT NULL`, `SPF = 'ok'`, `DKIM = 'ok'`). If Tenant B currently holds a verified sendable `name`, a stale `"off"` call from Tenant A's released job is safely ignored (`kumomta_set_domain_sending_stale_ignored`) and cannot disable Tenant B's domain. (If the *active* owner itself degrades SPF/DKIM, no active sendable owner exists, so `"off"` applies immediately!)
4. **Already-Accepted vs. Not-Yet-Accepted Messages:**
   - *Not yet accepted by KumoMTA:* Blocked at `submit()` or KumoMTA generation check; finalized `failed` (`SEND_DOMAIN_NOT_VERIFIED`).
   - *Already accepted by KumoMTA prior to takeover:* Already DKIM-signed under Tenant A's key and spooled at injection time (cannot be recalled retroactively); subsequent delivery results still correlate strictly to Tenant A's `send_messages` row (`tenant_id = Tenant A`, never affecting Tenant B).

---

## 10. Concurrency, Recovery, Consistency, Locking (`L1` → `L8`), and Retry Strategy

### 10.1 MySQL ↔ Redis State Machine, HTTP 5xx Safety & Transaction Boundaries (Approved Q1 Option A + Finding 1)

**Authoritative Source of Truth:** **MySQL** (`mta_sending_ips`, `mta_domains`, `mta_submission_dedupe`, plus authoritative `domains`/`ip_addresses`/`ip_pools`/`send_messages`).  
**Redis Role:** Secondary KumoMTA-side fast-path deduplication & per-recipient acceptance receipt store using an atomic Redis Lua `EVAL` inside KumoMTA's `http_message_generated` hook:
1. Check `GET mta:kumo:dedupe:ready_epoch` → if absent, return `NOT_READY` (fail closed, zero spooling!).
2. Execute `SET mta:kumo:dedupe:<messageId>:<recipientHash> "accepted:<spoolId>" NX EX <redisTtlSec>` (where `<recipientHash> = sha256(normalizedRecipient)` — zero PII, multi-recipient safe).

```
[pre-flight before INSERT IGNORE]
   • Authoritative tenant/domain/IP validation (§9.2)
   • Compute canonical submission_fingerprint (§10.2)
   • Check MySQL mta_submission_dedupe for existing message_id:
     - If accepted & fingerprint matches & tenant matches -> return { smtpResponse, deduplicated: true } (zero HTTP, zero Redis!)
     - If accepted/in_flight & (fingerprint mismatch OR tenant mismatch) -> throw MailServerValidationError (zero HTTP, state untouched!)
   • Check Redis readiness sentinel GET mta:kumo:dedupe:ready_epoch (§10.3):
     - If absent or Redis unreachable -> FAIL CLOSED:
       * brand-new messageId -> transient_not_accepted (zero INSERT, zero HTTP, IP refunded)
       * existing in_flight  -> outcome_unknown (state preserved)

[absent]
   │  (1) Single atomic statement BEFORE HTTP call:
   │      INSERT IGNORE INTO mta_submission_dedupe
   │        (message_id, tenant_id, submission_fingerprint, status, attempt_token, recipient_hashes, expires_at, created_at, updated_at)
   │      VALUES (?, ?, ?, 'in_flight', T1, ?, NOW+mysqlRetentionDays, NOW, NOW)
   ▼
[in_flight (attempt_token=T1, submission_fingerprint=FP, recipient_hashes=[h1..hN])]
   ├──► (2a) PROVEN pre-accept refusal ONLY:
   │         • TCP ECONNREFUSED / ENOTFOUND / EAI_AGAIN before request bytes sent
   │         • HTTP 401 / 403 (Axum auth/trusted_hosts layer before inject_v1)
   │         • HTTP 400 / 413 / 422 (Axum JSON/body/schema rejection before recipient loop) -> permanent_rejected
   │         • HTTP 200 with success_count=0 AND duplicate_count=0 AND fail_count=N:
   │             - all 5xx permanent errors -> permanent_rejected
   │             - any 4xx / MAILREAL_DEDUPE_NOT_READY / MAILREAL_DOMAIN_GENERATION_MISMATCH -> transient_not_accepted
   │         └─► Fenced DELETE WHERE message_id=? AND status='in_flight' AND attempt_token=T1 ──► [absent]
   │
   ├──► (2b) Full acceptance (HTTP 200 where success_count + duplicate_count == N):
   │         └─► Fenced UPDATE SET status='accepted', smtp_response=?, expires_at=NOW+mysqlRetentionDays, updated_at=NOW
   │             WHERE message_id=? AND status='in_flight' AND attempt_token=T1 ──► [accepted]
   │             (returns deduplicated: success_count === 0)
   │
   ├──► (2c) ALL AMBIGUOUS OUTCOMES (NEVER DELETE in_flight!):
   │         • ALL HTTP 5xx (500, 502, 503, 504, any 5xx)
   │         • HTTP 408 / 429 / unexpected non-200 status
   │         • Partial HTTP 200 (0 < success_count + duplicate_count < N)
   │         • AbortSignal abort, request timeout, ECONNRESET/EPIPE/truncated JSON, MySQL write failure after HTTP 200
   │         └─► Row stays [in_flight] -> throws MailServerSubmissionError("outcome_unknown", ...)
   │             • send.jobs.ts immediately probes getSubmissionStatus(messageId) (Redis MGET [h1..hN]):
   │               - All N keys have "accepted:*" prefix -> promote MySQL [in_flight] -> [accepted], finalize sent (zero duplicate!)
   │               - < N keys present & row fresh (< 90s) -> return "unknown" (do not overlap)
   │               - < N keys present & row stale (>= 90s) & Redis ready_epoch present -> fenced CAS attempt_token (T1 -> T2)
   │                 and re-POST /api/inject/v1 (KumoMTA SET NX EX skips already-accepted subset via MAILREAL_DUPLICATE_MESSAGE_ID!)
   │               - Redis ready_epoch absent or Redis unavailable -> FAIL CLOSED (outcome_unknown; never bypass dedupe!)
   ▼
[accepted (tenant_id, submission_fingerprint, smtp_response, expires_at)]
   └──► Any re-submit with matching fingerprint & tenant while unexpired returns { smtpResponse, deduplicated: true } directly from MySQL.
        Pruned ONLY when expires_at < NOW(3) - 1h AND send_messages.status NOT IN ('queued','sending').
```

### 10.2 Deterministic Submission Fingerprint Specification (Finding 2)
`computeSubmissionFingerprint(input)` produces `sha256Hex(JSON.stringify(canonicalTuple))` (64 lowercase hex chars) over a strict versioned tuple (`"submit-fp-v1"`):
1. `version`: `"submit-fp-v1"`
2. `tenantId`: `input.tenantId.trim().toLowerCase()`
3. `from`: `normalizeEmailAddress(input.from)`
4. `envelopeSender`: `b+${input.messageId.trim().toLowerCase()}@bounce.${fromDomain}`
5. `to`: sorted unique `normalizeEmailAddress` array (kept separate from `cc`/`bcc` so moving an address between `to`, `cc`, and `bcc` produces a different fingerprint!)
6. `cc`: sorted unique `normalizeEmailAddress` array (`[]` when absent)
7. `bcc`: sorted unique `normalizeEmailAddress` array (`[]` when absent)
8. `replyTo`: `input.replyTo ? normalizeEmailAddress(input.replyTo) : null`
9. `subject`: exact UTF-8 string (zero trimming or case folding)
10. `html`: `input.html !== undefined ? input.html : null` (exact UTF-8 string; `undefined` distinct from `""`)
11. `text`: `input.text !== undefined ? input.text : null` (exact UTF-8 string; `undefined` distinct from `""`)
12. `headers`: sorted `[keyLower, exactValue][]` array of effective outbound custom headers (after stripping prohibited/`x-mailreal-*` headers; exact values preserved)
13. `attachments`: sorted array of `[filename, contentType.trim().toLowerCase(), content.byteLength, sha256Hex(content)]` (sorted lexicographically by tuple JSON — zero raw bytes stored in DB!)
- *Intentionally excluded:* `sourceIp` (legitimate IP rotation on retry across days/blocklists) and `tags` (non-transmitted platform metadata).
- *Mismatch policy:* If `existing.submission_fingerprint !== incomingFingerprint` or `existing.tenant_id !== normalizedTenantId`, throw `MailServerValidationError("Submission payload mismatch for existing messageId")` immediately — zero KumoMTA HTTP call, zero modification or deletion of `mta_submission_dedupe`.

### 10.3 Fail-Closed Redis Data-Loss Recovery Procedure (Finding 3)
1. **Detection:** Every Node `submit()` (for non-`accepted` rows) and every KumoMTA `http_message_generated` invocation checks `GET mta:kumo:dedupe:ready_epoch`. After a Redis flush, restart without AOF, or failover to an empty replica, `ready_epoch` is `nil`.
2. **Fail-Closed Gate (Zero Bypass While Incomplete):**
   - While `ready_epoch` is `nil` (or Redis is unreachable):
     - KumoMTA's atomic Redis Lua `EVAL` refuses every injection with `421 4.7.0 MAILREAL_DEDUPE_NOT_READY` (zero spooling).
     - Node's `submit()` still serves already-`accepted` duplicates directly from MySQL, but refuses brand-new `messageId`s with `transient_not_accepted` (no `INSERT IGNORE`, no HTTP call, IP refunded) and refuses stale `in_flight` takeovers with `outcome_unknown`.
   - When Redis comes back online empty before rehydration finishes, `ready_epoch` is STILL `nil`, so both Node and KumoMTA remain fail-closed until rehydration completes 100%.
3. **Single-Runner Multi-Instance Rehydration (`rehydrateDedupeCache(batchSize = 500)`):**
   - **Coordination across multiple API/worker/KumoMTA instances:** Acquires MySQL exclusive lock row in existing `system_locks` (`name = 'mta_kumomta_redis_rehydrate'`) using the same single-runner pattern as `send.jobs.ts`. Concurrent callers seeing the lock held wait/skip without racing.
   - **Trigger:** Invoked automatically on API/worker startup when `MAIL_SERVER_PROVIDER=real` and `ready_epoch` is `nil`, plus exposed as an idempotent Ops recovery trigger (`rehydrateDedupeCache`) and throttled self-healing check (with Ops alert `kumomta_redis_dedupe_not_ready` emitted on detection).
   - **Step 1 — Reconstruct `accepted` rows:** Keyset-page `mta_submission_dedupe` (`WHERE status = 'accepted' AND expires_at > UTC_TIMESTAMP(3)` ordered by `message_id ASC`). For each `hash` in `recipient_hashes`, compute `remainingSec = Math.min(redisTtlSec, Math.ceil((expiresAt - now) / 1000))`; write `SET mta:kumo:dedupe:<messageId>:<hash> "accepted:mysql_rehydrated" NX EX <remainingSec>`.
   - **Step 2 — Reconstruct `in_flight` rows conservatively:** Keyset-page `mta_submission_dedupe` (`WHERE status = 'in_flight'`). For each `hash` in `recipient_hashes`, write `SET mta:kumo:dedupe:<messageId>:<hash> "inflight_post_flush" NX EX <redisTtlSec>` AND emit high-severity Ops alert `kumomta_inflight_ambiguous_after_redis_loss` listing the affected `messageId`s.
     - *Why `"inflight_post_flush"`?* KumoMTA's `SET NX EX` blocks blind duplicate re-injection of those ambiguous recipients, while Node's `getSubmissionStatus()` ONLY promotes rows whose keys start with `"accepted:"` — so `getSubmissionStatus()` continues returning `{ status: "unknown" }` (never falsely claiming `"accepted"`!).
   - **Step 3 — Consistency Verification & Completion Criteria:** Verify zero Redis write errors, confirm expected key count matches MySQL rows paged, spot-check sample keys via `MGET`, and verify `PING`.
   - **Step 4 — Publish Readiness Sentinel (Strictly Last):** Only after Steps 1–3 succeed completely, write `SET mta:kumo:dedupe:ready_epoch "ready:<epochUuid>:<isoTimestamp>"` (no TTL, persisted in Redis AOF) and release `system_locks`.
   - **Health Check & Failure Handling:** `getDedupeReadinessStatus()` reports `{ status: "ready" | "rehydration_required" | "redis_unavailable", epoch? }` for operational readiness probes. If Redis crashes mid-rehydration, `ready_epoch` is never set, all instances stay fail-closed, and re-running `rehydrateDedupeCache()` is 100% idempotent.

### 10.4 Reconciliation Horizon Trace & `getSubmissionStatus` Matrix (Finding 9)
- **All verified `submit()` call paths in `send.jobs.ts` (all preserve exact `messageId: row.id`):**
  1. Initial `deliver-email` (`send.jobs.ts:905, 962`).
  2. BullMQ retries (`attempts: 5`, exp backoff `1s..16s`, `send.jobs.ts:1016, 1144, 1293`).
  3. Capacity/blocklist `moveToDelayed` (`send.jobs.ts:457–503, 780–890` — before first submit).
  4. `reconcileSendDelivery` Pass 1 (`queued > 30s`, `recent` 0–31d + `aged` > 31d unbounded, `send.jobs.ts:1083–1156`, `email.repository.ts:408–418, 1197–1229`).
  5. `reconcileSendDelivery` Pass 2 (`sending` & `claimed_until < NOW(3)`, `recent` 0–31d + `aged` > 31d unbounded, `send.jobs.ts:1159–1305`, `email.repository.ts:1231–1253`) — probes `getSubmissionStatus(row.id)`, and if `!== "accepted"` resets to `queued` and re-enqueues `deliver-email` with the same `messageId` (while `cleanupOrphanSendPayloads`, `send.jobs.ts:1535`, preserves the S3 payload for all `queued`/`sending` rows!).
- **How Rev. 4 closes the 7-day vs. 31-day+ duplicate-delivery gap (without modifying `send.jobs.ts`):**
  - MySQL `mta_submission_dedupe` retains records for **>= 35 days** (`KUMOMTA_MYSQL_DEDUPE_RETENTION_DAYS`, min `32`), AND `pruneExpiredSubmissionDedupe()` never deletes any `accepted` row while `send_messages.status IN ('queued', 'sending')` (nor any `in_flight` row). Thus Pass 2 in BOTH `recent` (0–31d) and `aged` (> 31d) always sees `accepted` in MySQL and finalizes `sent` without re-submitting!
- **`getSubmissionStatus(messageId)` Truth Table:**
  | MySQL `mta_submission_dedupe` State | Redis `MGET` Over `recipient_hashes` | Returned `SubmissionStatusResult` |
  |---|---|---|
  | `accepted` (present — even if past `expires_at` before pruning) | *(Not queried)* | `{ status: "accepted", smtpResponse }` |
  | `in_flight` | All `N` keys start with `"accepted:"` | Promotes MySQL → `accepted`; returns `{ status: "accepted", smtpResponse }` |
  | `in_flight` | `< N` keys start with `"accepted:"` (incl. `"inflight_post_flush"`), OR `ready_epoch` absent, OR Redis unreachable | `{ status: "unknown" }` *(conservative; never claims `not_found` while `in_flight`)* |
  | Absent | *(No HTTP request could have been sent before `INSERT IGNORE`)* | `{ status: "not_found" }` |
  | MySQL unavailable / `signal.aborted` | — | Throws `MailServerSubmissionError("outcome_unknown", ...)` |

#### Actual Guarantees & Unavoidable Technical Limitations (Honest Scope)
- **Actual Guarantee:** Strong **at-most-once duplicate prevention across all single-component failures**, HTTP `5xx` ambiguity, concurrent workers, payload mutation attempts, mid-flight aborts, multi-recipient partial failures, domain takeovers, Redis flushes (fail-closed until rehydrated), and the full 31-day + `aged` reconciliation horizon for all MySQL-recorded `accepted` messages. **Does NOT claim mathematical 100% exactly-once across simultaneous multi-component failures.**
- **Documented Unavoidable Uncertainty Windows:**
  1. *Simultaneous double-failure (Node crash after KumoMTA accept before MySQL `accepted` + full Redis data loss before recovery):* `rehydrateDedupeCache()` marks those `in_flight` keys as `"inflight_post_flush"` (preventing duplicate re-injection, at the cost of holding those specific rows in `unknown` until Ops reconciles against KumoMTA logs/spool or the job fails). Mitigated operationally by Redis AOF (`appendonly yes`, `appendfsync everysec`).
  2. *KumoMTA internal hook-to-spool crash window:* Executing the atomic Redis Lua script inside `http_message_generated` before RocksDB spool fsync guarantees fail-closed on Redis outage, with a millisecond at-most-once bias if `kumod` crashes between Redis write and spool fsync.
  3. *Stuck `in_flight` exceeding Redis TTL (`72h`):* If a worker crashes after KumoMTA accept before MySQL `accepted` AND `reconcileSendDelivery` (which runs every 60s) fails to run for `> 72h`, Redis receipts expire before Pass 2 promotes the row (mitigated by `kumomta_inflight_dedupe_stale` alert at 24h and 1-minute reconciler schedule).

### 10.5 Locking (`L1` → `L8`) & Other Invariants
- `setSendingIp` CAS locks only `mta_sending_ips` by PK (`SELECT version ... FOR UPDATE` in short TX; never combined with `L1`–`L8`).
- `ensureDomain` / `setDomainSending` read authoritative `domains` outside locks and execute single-row atomic upserts on `mta_domains` (never combined with `L1`–`L8`).
- `rehydrateDedupeCache` uses `system_locks` (`mta_kumomta_redis_rehydrate`) outside `L1`–`L8`.
- No MySQL lock is ever held across KumoMTA HTTP calls.
- Node `submit()` checks authoritative `domains`, `mta_domains`, `ip_addresses`, `ip_pools`, and `mta_sending_ips` synchronously before calling `/api/inject/v1`, so `setDomainSending("off")`, domain takeovers, and IP disables take effect **immediately** regardless of KumoMTA Lua's `<= 30s` `kumo.memoize` TTL.

---

## 11. Error Handling, Logging, and Background-Job Behavior

- **`submit` Error Mapping (Strict Rev. 4 Classification):**
  - Invalid input, cross-tenant `messageId` mismatch, or `submission_fingerprint` mismatch on existing `messageId` → **`MailServerValidationError`**.
  - Domain not owned by `input.tenantId` / unverified / released / failed (takeover), KumoMTA HTTP `400`/`413`/`422`, or HTTP `200` with `success_count=0 & duplicate_count=0 & fail_count=N` where all errors are permanent `5xx` → **`MailServerSubmissionError("permanent_rejected", ..., smtpCode)`** (deletes fenced `in_flight` if created).
  - Domain `send_blocklisted_at IS NOT NULL`, `mta_domains` unprovisioned/off/stale-generation, disabled/unregistered/stale-version/wrong-pool/non-Send `sourceIp`, Redis `ready_epoch` absent or Redis down *before* `INSERT IGNORE`, MySQL outage *before* HTTP, TCP `ECONNREFUSED`/`ENOTFOUND`/`EAI_AGAIN` before bytes sent, HTTP `401`/`403`, or HTTP `200` with `success_count=0 & duplicate_count=0` and `4xx`/transient Lua error (`MAILREAL_DEDUPE_NOT_READY`, `MAILREAL_DOMAIN_GENERATION_MISMATCH`) → **`MailServerSubmissionError("transient_not_accepted", ...)`** (deletes fenced `in_flight` if created; IP refunded).
  - **ALL HTTP `5xx` (`500`, `502`, `503`, `504`, etc.)**, HTTP `408`/`429`/unexpected status, `AbortSignal` abort, timeout, socket reset/truncated JSON, concurrent fresh `in_flight`, partial multi-recipient HTTP `200` (`0 < accepted+dup < N`), Redis `ready_epoch` absent/down during stale `in_flight` takeover, or MySQL failure after HTTP `200` → **`MailServerSubmissionError("outcome_unknown", ...)`** (**NEVER deletes `in_flight` row**; IP reservation kept; `getSubmissionStatus` reconciles).
- **Logging:** Strictly metadata-only (`kumomta_submit_accepted`, `kumomta_submit_deduplicated`, `kumomta_submit_fingerprint_mismatch`, `kumomta_submit_failed`, `kumomta_dedupe_reconciled`, `kumomta_redis_dedupe_not_ready`, `kumomta_redis_dedupe_rehydrated`, `kumomta_inflight_ambiguous_after_redis_loss`, `kumomta_ensure_domain_stale_ignored`, `kumomta_set_domain_sending_stale_ignored`, `kumomta_expiration_mapped`, `kumomta_log_record_missing_identity`, `kumomta_ingest_processed`, `kumomta_ingest_failed`). Zero body/attachment/DKIM-key/secret logging.

---

## 12. Automated Testing Strategy

All Stage 2 tests execute **offline** (zero external network calls, zero DB/Redis mutations):

1. **`src/integrations/mail-server/kumomta/kumomta.mapper.test.ts`:**
   - Injection payload construction: `from`, `to`, `cc`, `bcc` (never in headers, present in `recipients`), `replyTo`, `subject`, `html`, `text`, Base64 attachments, reserved + `x-mailreal-*` header stripping, `Message-ID: <messageId@fromDomain>`, `X-MailReal-Message-Id`, `X-MailReal-Domain-Id`, `X-MailReal-Dkim-Key-Sha256`, VERP `b+<messageId>@bounce.<fromDomain>`, `template_dialect: "Static"`, `canonicalIp` IPv4/IPv6 parity.
   - `computeSubmissionFingerprint`: deterministic identical hash on reordered `to`/`cc`/`bcc`/headers/attachments; **distinct** hash when changing any of: `tenantId`, `from`, moving recipient between `to`/`cc`/`bcc`, `replyTo`, `subject` (case/whitespace), `html` vs `null` vs `""`, `text`, custom header value, attachment filename/contentType/bytes; invariant to `sourceIp` and `tags`.
   - Log record mapping for all 7 types (`Delivery`, `Bounce`, `OOB`, `TransientFailure`, `Delayed`, `Feedback`, conditional `Expiration`):
     - Conservative hard vs soft bounce classification (`InvalidRecipient`/`BadDomain`/`InactiveMailbox`/`NoSuchUser` hard; `QuotaIssues`/`MailboxFull`/`SpamBlock`/`PolicyRelated`/`ContentRelated`/`RateLimited`/4xx soft; `Uncategorized` `5.1.x`/`550` hard vs `5.2.2`/`550 policy` soft).
     - `Expiration` peer-only `smtpResponse` accuracy: real peer `peer_address` + `4xx` response preserved; pure local queue expiration (`peer_address: null` or `code: 0`) emits `smtpResponse: ""` (NEVER fabricated `"451 4.4.7 ..."`!) with internal `diagnostic.source = "mta_queue_expiration"`; uncorrelatable `Expiration` safely ignored.
     - `resultId` stability & uniqueness: identical across replay/key-reordering/epoch-vs-ISO timestamp; distinct across multi-recipient fan-out, distinct `num_attempts`, distinct `nodeid`, distinct `OOB`/`Feedback` inbound spool `id`; missing `id` or invalid `timestamp` safely ignored (never randomized!).
     - Multi-recipient `recipient: string[]` fan-out, `<...>` bracket stripping, `OOB` VERP correlation, `Feedback` ARF correlation, `65_535`-char `smtpResponse` cap, `Reception`/`AdminBounce` ignored.

2. **`src/integrations/mail-server/kumomta/kumomta.mail-server.test.ts` (real local `node:http` Fake KumoMTA Server):**
   - Full `POST /api/inject/v1` wire-level verification (single & multi-recipient `to`/`cc`/`bcc`).
   - **Finding 1 (HTTP 5xx & Ambiguous Errors):** HTTP `500`, `502`, `503`, `504`, mid-response socket reset, truncated JSON, timeout, and partial `200` all throw `outcome_unknown` and **preserve** `in_flight` row; subsequent `getSubmissionStatus` / stale retry recovers without duplicating already-accepted recipients. Proven pre-accept `401`/`403` (`transient_not_accepted`) and `400`/`413`/`422` (`permanent_rejected`) delete fenced `in_flight`.
   - **Finding 2 (`messageId` Payload Mutation Rejection):** Re-submitting same `messageId` with different `to`, `cc`/`bcc` swap, `subject`, `html`, `text`, `replyTo`, `headers`, `attachments`, or `tenantId` throws `MailServerValidationError`, makes 0 HTTP calls, and leaves original `mta_submission_dedupe` row untouched. Re-submitting with identical payload and a rotated `sourceIp` returns `deduplicated: true`.
   - **Finding 3 (Redis Data-Loss Fail-Closed & Rehydration):** Absent `mta:kumo:dedupe:ready_epoch` fails closed for new messages (`transient_not_accepted`) and stale `in_flight` (`outcome_unknown`), while already-`accepted` MySQL messages still return `deduplicated: true`; `rehydrateDedupeCache()` reconstructs `accepted` keys, marks `in_flight` keys as `"inflight_post_flush"` (never falsely promoting to `accepted`), publishes `ready_epoch` strictly last, and resumes normal submissions; concurrent `rehydrateDedupeCache()` calls serialize cleanly via lock.
   - **Findings 5 & 6 (Tenant Isolation & Domain Takeover):**
     - Cross-tenant `messageId`, cross-tenant dedicated IP, wrong-tier shared IP, dedicated-tenant trying shared IP (no fallback), `workspace`/`personal` IP, unconfirmed IP version → all refused before HTTP.
     - Tenant A → Tenant B domain takeover: delayed Tenant A `submit()` fails with `permanent_rejected` (`SEND_DOMAIN_NOT_VERIFIED`, zero email sent under Tenant B's key); stale Tenant A `ensureDomain` and `setDomainSending("off")` are ignored without modifying Tenant B's `mta_domains`; active owner degrading SPF/DKIM still applies `setDomainSending("off")` immediately; KumoMTA `MAILREAL_DOMAIN_GENERATION_MISMATCH` fails transiently without spooling.
   - **Finding 9 (35-Day Retention & Active-Message Pruning Guard):** `pruneExpiredSubmissionDedupe()` retains unexpired `< 35d` rows, skips expired `accepted` rows whose `send_messages.status` is still `queued` or `sending` (even > 35d!), never deletes `in_flight` rows, and prunes expired terminal rows in bounded batches.
   - Sequential & `Promise.all` concurrent duplicate `submit(messageId)`, post-start `AbortController`, `setSendingIp`/`getSendingIp` CAS + IPv6 canonicalization, `ensureDomain` + `setDomainSending` call ordering, `removeDomain`, out-of-scope `MailServerNotSupportedError`, log-spy redaction proof, `envSchema` validation tests (incl. prod `https:` requirement, distinct `KUMOMTA_CONFIG_SECRET !== KUMOMTA_WEBHOOK_SECRET`, rotation `*_PREVIOUS` validation, `KUMOMTA_MYSQL_DEDUPE_RETENTION_DAYS >= 32`).

3. **`src/modules/send/events/kumomta-ingest.routes.test.ts`:**
   - Direct mode (`KUMOMTA_TRUST_PROXY=false`) vs trusted-proxy mode (`KUMOMTA_TRUST_PROXY=true`): spoofed `X-Forwarded-For` rejected (`403`), allowlist enforced (`403`).
   - **Finding 4 (Scoped Secrets, Rotation & Prod TLS/mTLS):**
     - `KUMOMTA_WEBHOOK_SECRET` works on `POST /internal/kumomta/events` and is rejected (`401`) on `GET /internal/kumomta/config/*`; `KUMOMTA_CONFIG_SECRET` works on config endpoints and is rejected (`401`) on events endpoint.
     - Active + `*_PREVIOUS` rotation both succeed; invalid/unconfigured secret returns `401`/`503`.
     - In `NODE_ENV=production`: plain HTTP to `/internal/kumomta/config/*` rejected (`403`); HTTPS (or trusted proxy `X-Forwarded-Proto: https`) accepted; `KUMOMTA_CONFIG_REQUIRE_MTLS=true` rejects missing/failed client cert header (`403`).
     - `GET /internal/kumomta/config/domains/:name` returns `404` for unverified, failed, released, or blocklisted domain (never decrypting key!), and `200` with `Cache-Control: no-store, private` only for verified sendable domain matching `mta_domains`.
   - `400` malformed JSON, `422` schema-invalid / batch `> 500`, `503` on 0 registered handlers or handler failure, `200 { received, enqueued, ignored }`.
   - End-to-end mocked pipeline: KumoMTA `Bounce` (`InvalidRecipient`) → `POST /internal/kumomta/events` → `DeliveryResultService.apply` → `bounced (hard)`, `suppressions` insert, `send.event_created` outbox, `send_health_daily` increment; correlatable `Expiration` → `bounced (soft)` with `smtpResponse: ""` and zero suppression insert.

4. **Offline Stage 2 Verification Commands:** `npx prisma validate`, `npm run check:circular`, `npm run lint`, `npm run typecheck`, targeted + existing Jest suites including `src/apps/route-guards.test.ts`.

---

## 13. Documentation & Reference Template Deliverables (Stage 2)

1. **`infra/kumomta/` Reference Templates (Approved Q4 — Option 4A):**
   - `init.lua`: private `start_http_listener` with TLS + `trusted_hosts`/auth; `http_message_generated` executing atomic Redis Lua `EVAL` (checking `mta:kumo:dedupe:ready_epoch` sentinel + per-recipient `SET NX EX`), fetching domain/IP config over HTTPS with `KUMOMTA_CONFIG_SECRET`, verifying `X-MailReal-Domain-Id` & `X-MailReal-Dkim-Key-Sha256` generation match before `kumo.dkim.rsa_sha256_signer`, stripping internal `X-MailReal-*` headers, setting egress routing, `get_egress_source`, `get_egress_pool`, `iana.toml` bounce classifier, OOB/FBL, and `log_hooks:new_json` posting to `/internal/kumomta/events` with `KUMOMTA_WEBHOOK_SECRET`.
   - `shaping.toml`, `docker-compose.kumomta.yml`, `README.md`.
   - Zero real secrets/keys/IPs; explicitly labeled as declarative reference templates (not a production-readiness claim) with full Ops review checklist (`BR-26` Egypt hosting, static IPs + PTR + port 25, `_spf.mailreal.eg` & `bounce.mailreal.app`, internal HTTPS/mTLS certs, Nginx `/internal/*` block + log redaction, separate `KUMOMTA_CONFIG_SECRET` / `KUMOMTA_WEBHOOK_SECRET` & rotation runbook, Redis AOF + ACLs + `rehydrateDedupeCache` runbook, pinned KumoMTA image tag & `iana.toml` path, live `Expiration`/`OOB`/`Feedback`/5xx spot checks, initial `mail.ensure-domain` backfill for pre-existing verified Send domains).
2. **`AGENT/PR/send-kumomta-adapter.md`** — Standardized 10-section PR description (no plan links).
3. **`AGENT/features/send-kumomta-adapter/IMPLEMENTATION_REPORT.md`** — Full report + all 4 mandatory history sections.
4. **`AGENT/features/send-kumomta-adapter/HANDOFF.md`** — Updated 12-section verified handoff.
5. **`AGENT/api/testing/send-kumomta-ingest-api.md`** + `AGENT/api/testing/api-inventory.md` update.
6. **`AGENT/project-context/` updates:** `EXTERNAL_INTEGRATIONS.md`, `CONFIGURATION_REFERENCE.md`, `DATABASE_ARCHITECTURE.md`, `API_ARCHITECTURE.md`, `AUTHENTICATION_AND_SECURITY.md`, `KNOWN_LIMITATIONS_AND_RISKS.md`.
7. **`docs/postman/Mail-Real all team.postman.json`** — Minimal additive folder for the internal KumoMTA endpoints using `{{...}}` placeholders only, JSON-validated.

---

## 14. Implementation Order and Dependencies (Pre-Stage-2 Gate Enforced)

1. **Mandatory Pre-Stage-2 Git & Worktree Gate (Approved Q5 — Existing Worktree Only):**
   - Do NOT begin until explicit Stage 2 authorization is granted.
   - Verify the existing worktree is clean (`git status --short` empty).
   - Fetch `origin/main` and verify local `main` matches the intended latest `origin/main` (including the user's merged workspace-hardening work). If the worktree is dirty or the merged base cannot be verified → **STOP and report the blocker** (never create a sibling worktree or modify user work).
   - Create `feat/send-KumoMTA` from that updated `main` inside the existing worktree and confirm the exact base commit SHA and branch name before modifying any file.
2. **Configuration, Logger Redaction & Prisma Schema/Migration Source Files:**
   - Update `src/config/env.ts`, `.env.example`, `src/core/logger/logger.ts`.
   - Prepare `prisma/schema/send.prisma`, `prisma/migrations/<timestamp>_mta_kumomta_state/migration.sql`, `src/core/db/tenant-scope.ts`, `prisma/README.md` (source only; no DB commands).
3. **KumoMTA Types, Mapper, MySQL+Redis State Store, Authority Resolver & Adapter:**
   - Implement `kumomta.types.ts`, `kumomta.mapper.ts`, `kumomta.state-store.ts`, `kumomta.mail-server.ts`, and wire `src/integrations/mail-server/index.ts`.
4. **Internal Ingest & Config Endpoints + `src/apps/api.ts` Wiring:**
   - Implement `kumomta-ingest.schemas.ts`, `kumomta-ingest.routes.ts`, export in `src/modules/send/index.ts`, mount `/internal` in `src/apps/api.ts`, and register `mailServer.onDeliveryResults(deliveryResultService.enqueue)` inside `startApiServer()`.
5. **Declarative Reference Templates (`infra/kumomta/`):**
   - Author `init.lua`, `shaping.toml`, `docker-compose.kumomta.yml`, `README.md`.
6. **Tests & Offline Verification:**
   - Author all 3 test suites and run `npx prisma validate`, `npm run check:circular`, `npm run lint`, `npm run typecheck`, and Jest suites.
7. **Documentation & Postman Collection:**
   - Update Postman (JSON-validated), API docs, project-context docs, PR doc, implementation report, and handoff; stop before Pre-PR Verification Gate / Stage 3.

# Implementation Plan — Send KumoMTA Outbound Adapter & Delivery-Result Ingest (Rev. 3 — Final Stage 1 Review)

**Feature Folder:** `AGENT/features/send-kumomta-adapter/`  
**Intended Feature Branch:** `feat/send-KumoMTA` *(destination only — NOT created during Stage 1)*  
**Status:** Stage 1 (Rev. 3) — Plan Updated & Comprehensively Audited; **Stage 2 NOT Authorized**  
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
   - **Do NOT modify** `src/modules/send/send.jobs.ts`, `src/integrations/mail-server/fake.mail-server.ts`, `src/modules/send/events/event.service.ts`, `src/modules/send/ip-pools/*`, or `src/apps/worker.ts`.
2. **HTTP Message Injection (`submit` → `POST /api/inject/v1`):**
   - Build the outbound message from `from`, `to`, `cc`, `bcc`, `replyTo`, `subject`, `html`, `text`, `attachments`, and `headers`, and inject via `POST /api/inject/v1` with `"template_dialect": "Static"` (so literal `{{ ... }}` in customer content/headers is never parsed as Mini Jinja).
   - Set `Message-ID: <messageId@fromDomain>` and `X-MailReal-Message-Id: <messageId>`.
   - Use VERP envelope sender `b+<messageId>@bounce.<fromDomain>` on `bounce.<fromDomain>`.
   - Keep `bcc` strictly in SMTP `recipients` (never in message headers).
   - Deduplicate re-submissions of the same `messageId` for **at least 24 hours** (default **72 hours**, validated `24..168`): must not send a second email and must return `{ smtpResponse, deduplicated: true }`.
   - Propagate `options?.signal` (`AbortSignal`); an abort/timeout after submission starts throws `MailServerSubmissionError("outcome_unknown", ...)`.
   - Never log message bodies (`html`/`text`), attachments, raw headers, DKIM private keys, or credentials.
3. **Sending IPs & Pool Isolation (`FR-DLV-03`, `FR-DLV-04`):**
   - Route each message through the `sourceIp` chosen by `ipSelectionService`, inside its tenant's Send pool (`send_trial`, `send_trusted`, `dedicated`), strictly separate from `workspace` and `personal` IPs.
   - Refuse submission transiently (`MailServerSubmissionError("transient_not_accepted", ...)`) if `sourceIp` is disabled, unregistered, or belongs to a non-Send pool (`workspace`/`personal`).
   - Implement `setSendingIp(address, config, version)` and `getSendingIp(address)` with atomic monotonic `bigint` compare-and-set persisted durably in MySQL (`mta_sending_ips`), using the exact same IP canonicalization (`canonicalIp`) as `ip-pool.schemas.ts`.
4. **DKIM & Domain Sending Control (`FR-API-07`, `BR-19`):**
   - Provision each domain's active `dkim_selector` and decrypted `dkim_private_key_enc` via `ensureDomain(name, dkimSelector, dkimPrivateKey)`, stored AES-256-GCM encrypted at rest in MySQL (`mta_domains`).
   - Sign every outbound message with the domain's active key; never fall back to unsigned sending (refuse submission transiently if DKIM key is unprovisioned or `sending_state = 'off'`).
   - `setDomainSending(name, "on" | "off")` stops or restores outbound mail for the domain without affecting inbound mail, and works safely regardless of call ordering relative to `ensureDomain`.
5. **Internal Delivery-Result Ingestion & Read-Only Config Endpoints (`FR-API-09`, `FR-API-11`, `FR-API-12`, `FR-DLV-02`):**
   - Mount `POST /internal/kumomta/events` on `src/apps/api.ts` (blocked from the internet at Nginx/LB + fail-closed trusted-client-IP CIDR allowlist + timing-safe 32-byte+ Bearer secret).
   - Map single or batched KumoMTA JSON log records (`Delivery`, `Bounce`, `OOB`, `TransientFailure`, `Delayed`, `Feedback`, and conditionally `Expiration`) to `DeliveryResult` with full receiving-server `smtpResponse` and deterministic byte-exact `resultId`, passing each to registered `onDeliveryResults` handlers (`deliveryResultService.enqueue`).
   - Fail closed (`503 SERVICE_UNAVAILABLE`) if no `onDeliveryResults` handler is registered or if enqueueing fails (so KumoMTA retries at-least-once and never silently drops delivery results).
   - Mount authenticated, read-only internal config endpoints (`GET /internal/kumomta/config/domains/:name` and `GET /internal/kumomta/config/sending-ips/:address`) under the same IP/CIDR + Bearer security middleware (`Cache-Control: no-store`).
6. **Declarative KumoMTA Reference Templates (`infra/kumomta/`):**
   - Provide `init.lua`, `shaping.toml`, `docker-compose.kumomta.yml`, and `README.md` with placeholders only (zero real secrets/keys/IPs) and explicit Ops review caveats (not a production-readiness claim).
7. **Automated Offline Tests:**
   - Jest suites for the mapper, adapter (running against a real local `node:http` fake KumoMTA server), MySQL/Redis consistency & crash-recovery logic, and internal routes, plus `npx prisma validate`, `npm run check:circular`, `npm run lint`, and `npm run typecheck`.

### 1.3 Explicitly Out of Scope & Preserved Infrastructure Blockers
- **Already on `main` (do not rebuild or modify):**
  - `src/modules/send/send.jobs.ts`, `src/integrations/mail-server/fake.mail-server.ts`, `src/modules/send/ip-pools/*`, `src/modules/send/events/event.service.ts`, `src/apps/worker.ts`.
- **Deferred to the mailbox-server task:**
  - All mailbox, webmail, routing, shared-mailbox ACL, Sieve filter, account-state, export, and IMAP migration methods on `MailServer` (`setAccountState`, `readAccountState`, `ensureMailbox`, `removeMailbox`, `getUsage`, `setDomainRouting`, `getDomainRouting`, `setMailboxAccess`, `getMailboxAccess`, `setMailboxFilters`, `getMailboxFilters`, `copyMailboxMessagesBatch`, `appendMessages`, `exportMailboxMessages`, `findExistingKeys`, `validateFolder`, `listFolders`, `listMessages`, `getMessage`, `setFlags`, `moveMessage`, `sendMessage`, `saveDraft`, `search`).
- **Explicit Original Task Blockers (Preserved Verbatim — Unresolved External Prerequisites):**
  The original task description states that this work is **blocked until both of these are done**:
  1. **The mail-server choice is approved** (`Architecture §20 item 4`).
  2. **The KumoMTA server is ready:** static sending IPs (Egypt-hosted per `BR-26`), outbound port 25 open, PTR records, and DNS for `_spf.mailreal.eg` and `bounce.mailreal.app`.
  - *Scope boundary note:* Offline Stage 2 implementation and unit testing against a fake KumoMTA HTTP server (AC-3, code/log portion of AC-5, AC-6) can proceed only if the user explicitly waives/sequences the blockers for offline code delivery; live server delivery & production enablement (AC-1, AC-2 live bounce, AC-4 live auto-pause, AC-5 network firewall check) remain strictly blocked until both prerequisites are completed.

### 1.4 Acceptance Criteria Mapping
| # | Acceptance Criterion | Verification Mechanism |
|---|---|---|
| AC-1 | With `MAIL_SERVER_PROVIDER=real` on the server, a Send message reaches an external Gmail inbox with valid DKIM signature for the customer domain, `Return-Path` on `bounce.<domain>`, and source IP from the right pool. | Offline tests verify payload, headers, VERP `envelope_sender`, DKIM provisioning, and IP routing; live Gmail delivery remains blocked until the KumoMTA server & DNS/PTR prerequisites are ready. |
| AC-2 | A message to a non-existent address ends as `bounced` (`hard`) in Send logs with the receiving server's reason, adds the address to `suppressions`, and fires the customer webhook. | Offline test feeds KumoMTA `Bounce`/`OOB` (`InvalidRecipient`) through `POST /internal/kumomta/events` → `onDeliveryResults` → `DeliveryResultService.apply` asserting `bounced (hard)`, `smtpResponse`, suppression insert, and `send.event_created` outbox; live bounce requires live KumoMTA server. |
| AC-3 | Re-submitting the same `messageId` sends only one email and returns `deduplicated: true`. | Sequential, concurrent, multi-recipient, Redis-flush, and post-timeout recovery unit tests against local fake KumoMTA HTTP server. |
| AC-4 | Real results crossing bounce/complaint thresholds pause the account using existing logic. | Verified via `DeliveryResult` feeding unchanged `DeliveryResultService` (`send_health_daily`) + existing `HealthService`; live E2E requires live KumoMTA server. |
| AC-5 | No message body or secret appears in logs, and KumoMTA's HTTP API is not reachable from outside. | Log-spy tests assert bodies/attachments/DKIM keys/tokens never appear in Pino logs or error messages; internal endpoint IP/CIDR + trusted-proxy + Bearer tests verify fail-closed rejection; firewall/Nginx isolation verified by Ops. |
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

### 2.2 Codebase & KumoMTA Audit Findings (Verified Against Actual Source)
1. **Multi-Recipient `/api/inject/v1` vs. `http_message_generated` Hook (Critical Audit Catch):**
   - KumoMTA executes `http_message_generated(msg)` **once per envelope recipient** inside a single `POST /api/inject/v1` call.
   - Using a single message-only Redis key (`SET mta:kumo:dedupe:<messageId> 1 NX EX`) inside `http_message_generated` would reject recipient #2..N of a valid multi-recipient (`to`/`cc`/`bcc`) email as duplicates on the first send!
   - **Resolution:** Key KumoMTA's atomic Redis `SET NX EX` **per `(messageId, sha256(recipientLower))`**: `SET mta:kumo:dedupe:<messageId>:<recipientHash> "accepted:<spoolId>" NX EX <ttlSec>`, while storing `recipient_hashes JSON` (zero PII) on MySQL `mta_submission_dedupe` so `getSubmissionStatus(messageId)` can inspect all recipients in one Redis `MGET`!
2. **`mta_domains` Call-Ordering Safety (`setDomainSending` vs `ensureDomain`):**
   - `FakeMailServer.setDomainSending` works even if called before `ensureDomain` (upserting `sending` with empty selector/key). If `mta_domains.dkim_selector` and `dkim_private_key_enc` were `NOT NULL`, calling `setDomainSending` before `ensureDomain` would either silently affect 0 rows or store `""` (causing `decrypt("")` to crash).
   - **Resolution:** Make `dkim_selector` and `dkim_private_key_enc` nullable as an atomic pair (`CHECK ((dkim_selector IS NULL) = (dkim_private_key_enc IS NULL))`). `ensureDomain` upserts `(dkim_selector, dkim_private_key_enc)` preserving `sending_state`; `setDomainSending` upserts `sending_state` preserving `(dkim_selector, dkim_private_key_enc)`. Both `submit()` and `GET /internal/kumomta/config/domains/:name` require `sending_state = 'on'` AND non-null selector/key.
3. **Zero Silent Drop When No `onDeliveryResults` Handler Is Registered & Clean `api.ts` Wiring:**
   - `worker.ts:462` registers `mailServer.onDeliveryResults(deliveryResultService.enqueue)` for the worker process, while `api.ts` runs in a separate OS process.
   - Registering `mailServer.onDeliveryResults(...)` at module top-level in `api.ts` would mutate `fakeMailServer.calls` during unrelated tests that import `app`.
   - **Resolution:** Register `mailServer.onDeliveryResults(deliveryResultService.enqueue)` in `startApiServer()` (and inside the KumoMTA adapter factory when `MAIL_SERVER_PROVIDER === "real"` or via explicit route DI in tests), AND make `KumoMtaMailServer.ingestLogRecords()` throw a retryable error (`503 SERVICE_UNAVAILABLE`) if `deliveryResultHandlers.size === 0` so delivery results can never be acknowledged with `200 OK` without being enqueued!
4. **Prisma `PLATFORM_GLOBAL_MODELS` Naming (`src/core/db/tenant-scope.ts`):**
   - `PLATFORM_GLOBAL_MODELS` stores **PascalCase Prisma model names** (`"IpPool"`, `"IpAddress"`, `"SendMessageAlert"`). The 3 new models MUST be named `MtaSendingIp`, `MtaDomain`, `MtaSubmissionDedupe` and registered under those exact PascalCase names in `tenant-scope.ts`.
5. **IPv6 Canonicalization Parity (`src/modules/send/ip-pools/ip-pool.schemas.ts:13–17`):**
   - `ip-pool.schemas.ts` canonicalizes IPv6 via WHATWG `new URL("http://[" + trimmed + "]").hostname.slice(1, -1)`. `KumoMtaMailServer` MUST use the exact same `canonicalIp` normalization on `setSendingIp`, `getSendingIp`, `submit` (`sourceIp`), and `GET /internal/kumomta/config/sending-ips/:address`.
6. **Express Error Semantics (`src/core/http/error-handler.ts:115–146` & `src/core/errors/error-codes.ts`):**
   - Malformed JSON syntax fails in `express.json()` before route handlers and returns **`400 VALIDATION_FAILED`** (not `422`); payloads `> 10mb` return **`413 PAYLOAD_TOO_LARGE`**; valid JSON failing Zod validation returns **`422 VALIDATION_FAILED`**.
   - Verified in `error-codes.ts`: `UNAUTHORIZED` (401), `FORBIDDEN` (403), `NOT_FOUND` (404), `VALIDATION_FAILED` (422), `PAYLOAD_TOO_LARGE` (413), `SERVICE_UNAVAILABLE` (503) all exist.
   - Verified in `cookie-origin-guard.ts`: pure `Authorization: Bearer` requests with no protected auth cookies pass through untouched without requiring `Origin` headers.
7. **`deliveryResultSchema` Strict Validation (`src/modules/send/events/event.schemas.ts:26–40`):**
   - Requires `resultId` (`1..255`, byte-exact), `messageId` (strict UUID), `recipient` (`3..320`), `type`, `bounceType` (present iff `type === "bounced"`), `smtpResponse` (non-optional string `<= 65_535`), and valid `occurredAt` (`Date`).
   - `kumomta.mapper.ts` must strip `<...>` brackets from recipient addresses (common in DSN/ARF reports), validate strict UUID `messageId`, truncate `smtpResponse` safely to `<= 65_535` chars, and validate non-NaN timestamps.
8. **Domain Lifecycle Reality (`domain.service.ts:797`, `dns-check.service.ts:400–491`, `mail.jobs.ts:552–612`):**
   - `dns-check.service.ts` emits `domains.domain_verified` and `domains.domain_degraded` for `purpose: "send"` and `"both"` domains; `mail.jobs.ts#handleEnsureDomainJob` already decrypts `dkim_private_key_enc` and calls `mailServer.ensureDomain` + `mailServer.setDomainSending`.
   - `domainService.deleteDomain` forbids deleting verified domains (`DOMAIN_IN_USE`) and does not currently call `mailServer.removeDomain`; on domain takeover (`domains.domain_released`), the prior tenant's domain becomes `status = "failed"` (blocking Send in `send.jobs.ts`), and the new tenant's `domains.domain_verified` overwrites `mta_domains`. Domains verified *before* KumoMTA enablement require an operational `mail.ensure-domain` backfill before sending.
9. **Verified KumoMTA `Expiration` Semantics (`docs.kumomta.com/reference/log_record`, `configuration/queuemanagement`):**
   - `Expiration` (`RecordType::Expiration`) is a **terminal** event emitted when a message exceeds queue `max_age` (default 7d) or `set_scheduling` expiry and is permanently dropped from the spool — distinct from non-terminal `TransientFailure` and `Delayed`.
   - Uses standard `JsonLogRecord` (`id`, `sender`, `recipient`, `meta`, optional `headers`/`response`, `bounce_classification`, `timestamp`; `size` may be `0` if body unloaded). Exact `response` population on unloaded expired messages remains to be spot-checked against the deployed `ghcr.io/kumocorp/kumomta` image version.

---

## 3. Approved Decisions, Conventions, and Unresolved Prerequisites

### 3.1 Approved Decisions (Locked — Do Not Reopen)
- **Q1 Approved — Option 1A (MySQL Durable State + Redis `SET NX EX` Fast Path):**
  - 3 platform-global MySQL tables: `mta_sending_ips`, `mta_domains` (AES-256-GCM encrypted `dkim_private_key_enc`), `mta_submission_dedupe`.
  - Authenticated, read-only internal config endpoints for KumoMTA Lua.
  - Per-recipient atomic Redis `SET NX EX` fast-path deduplication inside KumoMTA `http_message_generated`.
- **Q2 Approved — Option 2A (`POST /internal/kumomta/events` in `src/apps/api.ts`):**
  - Fail-closed IP/CIDR allowlist (`KUMOMTA_WEBHOOK_ALLOWED_IPS`) + strict trusted-client-IP resolution (default `KUMOMTA_TRUST_PROXY=false` using `req.socket.remoteAddress`; optional `KUMOMTA_TRUST_PROXY=true` gated by `KUMOMTA_TRUSTED_PROXY_IPS`) + timing-safe 32-byte+ Bearer secret (`KUMOMTA_WEBHOOK_SECRET`) + Nginx/LB public `/internal/*` block + `503` on enqueue failure.
- **Q3 Approved — Option 3A (Conservative Hard vs. Soft Bounce + Conditional `Expiration`):**
  - Hard Bounce (`bounceType: "hard"`, triggers suppression) strictly for recipient/domain permanent failures (`InvalidRecipient`, `BadDomain`, `InactiveMailbox`, `NoSuchUser`, plus guarded `Uncategorized` `5.1.x`/`550`/`551`/`553` fallback only when no quota/transient/policy/content/rate-limit/connection/expiry condition applies).
  - Soft Bounce (`bounceType: "soft"`, never suppresses) for quota, mailbox-full, policy, content, spam-block, rate-limit, connection, DNS, expiry, `4xx`, and other non-recipient-permanent failures.
  - `Expiration` → `bounced (soft)` **only** when `type === "Expiration"` AND valid UUID `messageId` AND valid individual `recipient`(s) are reliably correlated; otherwise never fabricate a Bounce (log safely and ignore).
- **Q4 Approved — Option 4A (Declarative Reference Templates under `infra/kumomta/`):**
  - `init.lua`, `shaping.toml`, `docker-compose.kumomta.yml`, `README.md` — placeholders only, zero real secrets/keys/IPs, explicit Ops review caveats, not a production-readiness claim.
- **Q5 Approved — Existing Worktree Only (No Sibling Worktree):**
  - Intended branch name: `feat/send-KumoMTA` (NOT created in Stage 1).
  - No sibling worktree, no stashing/resetting/modifying user work. At Stage 2 start, verify clean existing worktree, verify current work is merged into `origin/main`, update local `main` against latest `origin/main`, and create `feat/send-KumoMTA` from that updated `main` (stop and report if dirty or unverified).
- **Retention Cleanup Scope (No `worker.ts` Changes Needed):**
  - `src/apps/worker.ts` remains untouched. `mta_submission_dedupe` cleanup (`pruneExpiredSubmissionDedupe`) runs via a throttled, non-blocking, bounded background sweep inside the adapter (at most once per hour, deleting `<= 1000` rows where `expires_at < NOW(3) - 1h`, isolated with `.catch()` so it never impacts `submit()` latency or correctness) AND is exposed as an idempotent method for Ops/CLI invocation.

### 3.2 Remaining Prerequisites (No New Approval Questions)
1. **Explicit Stage 2 Authorization:** Not yet granted.
2. **Pre-Stage-2 Git Base Alignment (Q5):** Currently `feat/workspace-hardening-and-staging-integrations` (`7099a73`) has been committed and pushed (working tree is clean), while `origin/main` is still at `2808da8` (PR not yet merged). Before Stage 2 creates `feat/send-KumoMTA`, `origin/main` must reflect the user's intended merged base and the worktree must be verified clean.
3. **External Infrastructure & Approval Blockers (Original Task):**
   - Formal approval of the mail-server choice (`Architecture §20`).
   - Provisioned Egypt-hosted KumoMTA server (`BR-26`) with static sending IPs, outbound port 25 open, PTR records, and DNS for `_spf.mailreal.eg` and `bounce.mailreal.app`.
   *(Required for live AC-1, AC-2, AC-4, and live AC-5 verification; also note KumoMTA image version spot-check for `Expiration` fields.)*

---

## 4. Existing Functionality and Components to Reuse

| Existing Component | Location | How Reused |
|---|---|---|
| `MailServer` interface & error classes | `src/integrations/mail-server/mail-server.interface.ts` | Implement `MailServer`, throw `MailServerValidationError` and `MailServerSubmissionError`. |
| `mailServer` proxy & selector | `src/integrations/mail-server/index.ts` | Wire `MAIL_SERVER_PROVIDER=real` → `KumoMtaMailServer`; keep `FakeMailServer` untouched. |
| AES-256-GCM encryption | `src/core/security/encryption.ts` (`encrypt`, `decrypt`) | Encrypt/decrypt `mta_domains.dkim_private_key_enc` at rest. |
| Secret strength & env schema | `src/config/secret-strength.ts`, `src/config/env.ts` (`keyMaterialSecret`) | Validate `KUMOMTA_WEBHOOK_SECRET` (`>= 32` decoded bytes, reject weak/placeholder in prod). |
| Timing-safe Bearer verification | `src/core/monitoring/metrics.routes.ts` (`timingSafeTokenEquals`) | Constant-time SHA-256 + `crypto.timingSafeEqual` verification of `Authorization: Bearer`. |
| Canonical IPv4/IPv6 formatting | `src/modules/send/ip-pools/ip-pool.schemas.ts` (`canonicalIp` semantics) | Identical IPv4/IPv6 normalization (shared pure helper or matching WHATWG URL serializer so `src/integrations/` never imports `src/modules/`). |
| Validation & email helpers | `src/core/http/validate.ts`, `src/modules/send/emails/email.schemas.ts` (`PROHIBITED_CUSTOM_HEADERS`, `normalizeEmailAddress`, `hasDisallowedControlChars`) | Validate internal routes and sanitize headers during `submit` (keep pure header/email rules duplicated-free via core/local leaf if needed to keep `integrations/` decoupled from `modules/`). |
| Delivery-result queue ingestion | `src/modules/send/events/event.service.ts` (`deliveryResultService.enqueue`), `event.schemas.ts` (`deliveryResultSchema`) | Invoked through `onDeliveryResults` callback; dedupes and applies via unchanged `worker.ts`. |
| IP pool sync & selection | `src/modules/send/ip-pools/{ip-pool.jobs.ts,ip-selection.service.ts}` | Unchanged; drives `setSendingIp`/`getSendingIp` and supplies `sourceIp` on `submit`. |
| Domain provisioning job | `src/modules/mail/mail.jobs.ts#handleEnsureDomainJob` | Unchanged; drives `ensureDomain` and `setDomainSending`. |
| Logger & redaction | `src/core/logger/logger.ts` | Metadata-only logging; extend `LOG_REDACT_PATHS`. |

*Boundary note:* `src/integrations/mail-server/kumomta/*` must NOT import `src/modules/*` (to guarantee `0` circular dependencies). Small pure primitives (`canonicalIp`, reserved-header set, email normalization) stay self-contained or in `src/core/security/network-guard.ts`.

---

## 5. Files / Modules to Create or Modify and Their Responsibilities

### 5.1 New Files
- `src/integrations/mail-server/kumomta/kumomta.types.ts` — KumoMTA `/api/inject/v1` request/response types, `KumoLogRecord` types, `KumoMtaConfig`, `MailServerNotSupportedError`.
- `src/integrations/mail-server/kumomta/kumomta.mapper.ts` — Pure functions: `canonicalizeIp`, `hashRecipientForDedupe`, `buildKumoInjectionPayload`, `mapKumoLogRecordToDeliveryResults`, `classifyBounce`, `formatSmtpResponse`, `buildKumoResultId`.
- `src/integrations/mail-server/kumomta/kumomta.state-store.ts` — `KumoMtaStateStore` interface, `PrismaRedisKumoMtaStateStore` (authoritative parameterized MySQL `Prisma.sql` + Redis `MGET`/`SET NX EX` receipt cross-check & rehydration + bounded expired-row pruner), and `InMemoryKumoMtaStateStore` for unit tests.
- `src/integrations/mail-server/kumomta/kumomta.mail-server.ts` — `KumoMtaMailServer` implementing Send-side `MailServer` methods (`submit`, `getSubmissionStatus`, `onDeliveryResults`, `setSendingIp`, `getSendingIp`, `ensureDomain`, `setDomainSending`, `removeDomain`) + `ingestLogRecords(payload)` (failing closed if 0 handlers registered) + `readDomainConfig(name)` + `readSendingIpConfig(address)` + `MailServerNotSupportedError` on out-of-scope methods.
- `src/modules/send/events/kumomta-ingest.schemas.ts` — Zod schemas for `POST /internal/kumomta/events` (single object or 1..500 batch) and internal config route params (`:name`, `:address`).
- `src/modules/send/events/kumomta-ingest.routes.ts` — Factory `createKumomtaIngestRoutes(...)` mounting `POST /kumomta/events`, `GET /kumomta/config/domains/:name`, `GET /kumomta/config/sending-ips/:address`, guarded by fail-closed trusted-client-IP CIDR allowlist + timing-safe Bearer middleware.
- `prisma/migrations/<timestamp>_mta_kumomta_state/migration.sql` — Additive migration for `mta_sending_ips`, `mta_domains`, `mta_submission_dedupe` (prepared only in Stage 2).
- `infra/kumomta/init.lua`, `infra/kumomta/shaping.toml`, `infra/kumomta/docker-compose.kumomta.yml`, `infra/kumomta/README.md` — Declarative reference KumoMTA templates (zero real secrets; explicit Ops caveats).
- Tests:
  - `src/integrations/mail-server/kumomta/kumomta.mapper.test.ts`
  - `src/integrations/mail-server/kumomta/kumomta.mail-server.test.ts` (real local `node:http` fake KumoMTA server + multi-recipient, partial-failure, Redis-flush, crash-recovery, CAS, pool-isolation, abort, redaction tests)
  - `src/modules/send/events/kumomta-ingest.routes.test.ts` (IP allowlist, `X-Forwarded-For` spoofing rejection, trusted-proxy mode, Bearer auth, 400/401/403/422/200/503 semantics, 0-handler 503 guard, config endpoints, end-to-end mocked bounce/suppression/webhook & conditional `Expiration` flow)

### 5.2 Modified Files
- `src/integrations/mail-server/index.ts` — Wire `MAIL_SERVER_PROVIDER=real` → `KumoMtaMailServer`; keep `FakeMailServer` untouched and refused in production; export KumoMTA adapter, error, and mapper helpers.
- `src/config/env.ts` & `.env.example` — Add production guard for `MAIL_SERVER_PROVIDER=fake` and add validated `KUMOMTA_*` env vars (`KUMOMTA_BASE_URL`, `KUMOMTA_AUTH_USER`, `KUMOMTA_AUTH_PASSWORD`, `KUMOMTA_WEBHOOK_SECRET`, `KUMOMTA_WEBHOOK_ALLOWED_IPS`, `KUMOMTA_TRUST_PROXY`, `KUMOMTA_TRUSTED_PROXY_IPS`, `KUMOMTA_DEDUPE_TTL_HOURS`, `KUMOMTA_REQUEST_TIMEOUT_MS`).
- `src/core/logger/logger.ts` — Add `text_body`, `html_body`, `key_data`, `kumoPassword` (and nested paths) to `LOG_REDACT_PATHS`.
- `src/apps/api.ts` — Mount `/internal` router (`kumomtaIngestRoutes`) and register `mailServer.onDeliveryResults(deliveryResultService.enqueue)` inside `startApiServer()` (avoiding test-time mutation of `fakeMailServer.calls`).
- `src/modules/send/index.ts` — Export `createKumomtaIngestRoutes` / `kumomtaIngestRoutes`.
- `prisma/schema/send.prisma`, `src/core/db/tenant-scope.ts` (add `"MtaSendingIp"`, `"MtaDomain"`, `"MtaSubmissionDedupe"` to `PLATFORM_GLOBAL_MODELS`), and `prisma/README.md`.
- **Untouched:** `src/modules/send/send.jobs.ts`, `src/integrations/mail-server/fake.mail-server.ts`, `src/modules/send/events/event.service.ts`, `src/modules/send/ip-pools/*`, `src/apps/worker.ts`.

---

## 6. Integrations and Dependencies

- **Zero new npm dependencies.** Uses Node 22 native `fetch` (`AbortSignal`), `node:http` (tests), `node:crypto`, `node:net` (`net.isIP`, `net.BlockList`), `zod`, existing Prisma `db`, and existing `redisConnection`.
- **Acyclic Module Boundaries (`npm run check:circular` = 0 cycles):**
  - `src/integrations/mail-server/kumomta/*` imports only `src/config/*`, `src/core/*`, and `../mail-server.interface.js` (zero imports from `src/modules/*`).
  - `src/modules/send/events/kumomta-ingest.*` imports `src/integrations/mail-server/index.js` and `src/core/*`.
  - `src/apps/api.ts` composes routes and wires `mailServer.onDeliveryResults(deliveryResultService.enqueue)` in `startApiServer()`.

---

## 7. Database and Prisma Schema Changes (Option 1A — Prepared Only in Stage 2)

### 7.1 Prisma Models & Hand-Written Constraints
All 3 models are platform-global (`PLATFORM_GLOBAL_MODELS`: `"MtaSendingIp"`, `"MtaDomain"`, `"MtaSubmissionDedupe"`), with zero SQL FKs to partitioned `send_messages`:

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
   - `dkim_selector VARCHAR(63) NULL`
   - `dkim_private_key_enc TEXT NULL` (AES-256-GCM versioned ciphertext via `encrypt()`; never plaintext)
   - `sending_state ENUM('on','off') NOT NULL DEFAULT 'off'`
   - `updated_at DATETIME(3) NOT NULL DEFAULT CURRENT_TIMESTAMP(3)`
   - Hand-written CHECK: `CONSTRAINT mta_domains_dkim_pair_chk CHECK ((dkim_selector IS NULL) = (dkim_private_key_enc IS NULL))`
3. **`MtaSubmissionDedupe` (`@@map("mta_submission_dedupe")`)**
   - `message_id CHAR(36) PRIMARY KEY`
   - `status ENUM('in_flight','accepted') NOT NULL`
   - `attempt_token CHAR(36) NOT NULL`
   - `recipient_hashes JSON NOT NULL` (sorted array of 64-char SHA-256 hex digests of normalized envelope recipients — zero PII; enables per-recipient `MGET` receipt verification and rehydration)
   - `smtp_response VARCHAR(1000) NULL`
   - `expires_at DATETIME(3) NOT NULL`
   - `created_at DATETIME(3) NOT NULL DEFAULT CURRENT_TIMESTAMP(3)`
   - `updated_at DATETIME(3) NOT NULL DEFAULT CURRENT_TIMESTAMP(3)`
   - Index: `INDEX mta_submission_dedupe_expires_at_idx (expires_at)`
   - Hand-written CHECKs:
     - `CONSTRAINT mta_submission_dedupe_accepted_resp_chk CHECK (status <> 'accepted' OR smtp_response IS NOT NULL)`
     - `CONSTRAINT mta_submission_dedupe_expiry_after_create_chk CHECK (expires_at > created_at)`
     - `CONSTRAINT mta_submission_dedupe_rcpt_hashes_chk CHECK (JSON_TYPE(recipient_hashes) = 'ARRAY' AND JSON_LENGTH(recipient_hashes) >= 1)`

### 7.2 Raw SQL & Stage 2 Migration Discipline
- `PrismaRedisKumoMtaStateStore` uses parameterized `Prisma.sql` queries so Stage 2 typechecking/unit tests do not block on gated `prisma generate`.
- Stage 2 prepares source files only (`prisma/schema/send.prisma`, migration SQL, `prisma/README.md`) and validates with `npx prisma validate`. Applying the migration and running `prisma generate` require a separately approved Pre-PR Verification Gate.

### 7.3 Retention & Cleanup of `mta_submission_dedupe`
- `expires_at = created_at + KUMOMTA_DEDUPE_TTL_HOURS` (`24..168`, default `72h`).
- `pruneExpiredSubmissionDedupe(batchSize = 1000)` deletes ONLY rows where `expires_at < DATE_SUB(NOW(3), INTERVAL 1 HOUR)` (1-hour clock-skew margin), ordered by `expires_at ASC`, bounded per batch.
- Triggered opportunistically at most once per hour (in-process throttled, detached `.catch()`, never delaying `submit()`), and exposed for standalone Ops invocation — keeping `src/apps/worker.ts` untouched while preventing unbounded table growth and never reopening the `>= 24h` dedupe window.

---

## 8. API Endpoints and Validation Changes

### 8.1 Trusted Client IP Resolution & Security Pipeline (All `/internal/kumomta/*` Routes)
Every `/internal/kumomta/*` route executes this exact fail-closed middleware pipeline before any handler runs:

1. **Trusted Client IP Extraction (`resolveInternalClientIp(req)`):**
   - Reads immediate TCP peer `req.socket.remoteAddress`, stripping IPv4-mapped IPv6 prefix (`::ffff:`). Missing or invalid IP (`net.isIP(peerIp) === 0`) → `403 FORBIDDEN`.
   - **Default (`KUMOMTA_TRUST_PROXY=false`):** Ignores `X-Forwarded-For` completely (`clientIp = peerIp`). Spoofed `X-Forwarded-For` headers have zero effect.
   - **Trusted proxy mode (`KUMOMTA_TRUST_PROXY=true`):** Requires valid non-empty `KUMOMTA_TRUSTED_PROXY_IPS` (enforced at boot in `env.ts`). Rejects (`403`) if `peerIp` is not in `KUMOMTA_TRUSTED_PROXY_IPS`; otherwise walks comma-separated `X-Forwarded-For` from **right to left** skipping trusted proxy hops and picks the first non-proxy valid IP (never trusting client-controllable leftmost values). Missing/malformed header → `403`.
2. **IP/CIDR Allowlist (`KUMOMTA_WEBHOOK_ALLOWED_IPS`):**
   - Parsed once at startup into `net.BlockList` (supports IPv4, IPv6, CIDR; defaults to `127.0.0.1,::1`; fails boot if empty/malformed when `MAIL_SERVER_PROVIDER=real`). Non-matching `clientIp` → **`403 FORBIDDEN`**.
3. **Timing-Safe Bearer Secret (`KUMOMTA_WEBHOOK_SECRET`):**
   - If secret is unconfigured (`< 32` decoded bytes) → fail closed **`503 SERVICE_UNAVAILABLE`** (and fails boot when `MAIL_SERVER_PROVIDER=real`).
   - Requires `Authorization: Bearer <token>` verified with `timingSafeTokenEquals`. Missing/wrong token → **`401 UNAUTHORIZED`**.
4. **Edge Reverse-Proxy Prerequisite (Ops):** External Nginx/LB MUST block `/internal/*` (`location ^~ /internal/ { return 404; }`).

### 8.2 `POST /internal/kumomta/events` — Payload Contract, Mapping Table & Response Semantics
- **Request Body:** Single KumoMTA JSON `LogRecord` object OR array of `1..500` objects (Zod-validated via `validate({ body })`; `.passthrough()` on individual records so KumoMTA optional diagnostic fields never break ingestion, while strictly enforcing object structure, non-empty `type`, and batch size `1..500`).
- **KumoMTA `RecordType` Mapping Table (Approved Q3 — Option 3A + Verified Conditional `Expiration`):**

| KumoMTA `type` | Mapped `DeliveryResult.type` | `bounceType` | Correlation & Conditions |
|---|---|---|---|
| `Delivery` | `delivered` | *(omitted)* | Valid UUID `messageId` + valid `recipient`(s). |
| `Bounce` | `bounced` | `"hard"` or `"soft"` | Valid UUID `messageId` + valid `recipient`(s). |
| `OOB` | `bounced` | `"hard"` or `"soft"` | Valid UUID `messageId` (incl. VERP `sender` `b+<uuid>@bounce.<domain>`) + valid `recipient`(s). |
| `TransientFailure` | `delivery_delayed` | *(omitted)* | Non-terminal retryable failure; valid UUID `messageId` + valid `recipient`(s). |
| `Delayed` | `delivery_delayed` | *(omitted)* | Non-terminal queue-delay notice; valid UUID `messageId` + valid `recipient`(s). |
| `Feedback` | `complained` | *(omitted)* | ARF complaint; correlates `messageId` via `meta`/`headers`/`Message-ID`/VERP and recipient via `feedback_report.original_rcpt_to` or `recipient`. |
| `Expiration` | `bounced` *(conditional)* | `"soft"` **(always soft, never hard)** | Mapped **ONLY** when `type === "Expiration"` (terminal spool expiry) **AND** a valid UUID `messageId` **AND** valid individual `recipient`(s) are correlated. If correlation fails, never fabricate a Bounce — log safely and increment `ignored`. |
| `Reception`, `AdminBounce`, `Rejection`, unknown | *(ignored)* | — | Counted in `ignored`; never enqueued. |

- **Conservative `bounce_classification` → `hard` vs `soft` (Approved Q3 — Option 3A):**
  - **Hard (`bounceType: "hard"`, triggers suppression):** `InvalidRecipient`, `BadDomain`, `InactiveMailbox`, `NoSuchUser`.
  - **Soft (`bounceType: "soft"`, never suppresses):** `QuotaIssues`, `MailboxFull`, `RateLimited`, `TransientFailure`, `NoAnswerFromHost`, `BadConnection`, `DNSFailure`, `MessageExpired`, `AutoReply`, `Greylisting`, `TooManyConnections`, `SpamBlock`, `SpamContent`, `ContentRelated`, `PolicyRelated`, `ProhibitedAttachment`, `VirusDetected`, `AuthFailure`, `RelayDenied`, `RelayingDenied`, `ProtocolErrors`, `BadConfiguration`, `InvalidSender`, `AdminBounce`, `RoutingErrors`, plus any `4xx` SMTP response.
  - **`Uncategorized` / missing classification fallback:** `"hard"` **only** when enhanced code is `5.1.x` OR SMTP code is in `{550, 551, 553}` AND response text does not match quota/mailbox-full/policy/spam/rate-limit/temporary patterns (`5.2.2`, `quota`, `mailbox full`, `over quota`, `policy`, `spam`, `blocklist`, `rate limit`, `try again`); otherwise `"soft"`.
- **Recipient & Field Normalization (`deliveryResultSchema` Compatibility):**
  - Strip `<...>` angle brackets around recipients, trim/lowercase, require length `3..320` and `@`.
  - Validate strict UUID `messageId` (normalized lowercase).
  - Format full `smtpResponse` from `response.{code, enhanced_code, content}` (fallback for `Feedback` from `feedback_report.feedback_type`/`user_agent`; fallback for `Expiration` without peer response: `"451 4.4.7 Message expired in MTA queue (max_age reached)"`), safely truncated to `<= 65_535` chars.
  - Deterministic byte-exact `resultId`: `kumo:v1:${sha256(JSON.stringify([type, kumoId, recipientNorm, timestampRaw, smtpCode, enhancedCode, bounceClass]))}` (72 ASCII chars, zero PII, identical on redelivery, distinct across attempts/outcomes).
- **Exact HTTP Response Semantics (Aligned with `error-handler.ts`):**
  | HTTP Status | Code | When Returned |
  |---|---|---|
  | `200 OK` | — | `{ received, enqueued, ignored }` — all valid Send records accepted by registered `onDeliveryResults` handler(s). |
  | `400 Bad Request` | `VALIDATION_FAILED` | Malformed JSON syntax rejected by `express.json()` (`error-handler.ts:139–145`). |
  | `401 Unauthorized` | `UNAUTHORIZED` | Missing/invalid Bearer token. |
  | `403 Forbidden` | `FORBIDDEN` | Caller IP outside `KUMOMTA_WEBHOOK_ALLOWED_IPS` (or unverified proxy peer). |
  | `413 Payload Too Large` | `PAYLOAD_TOO_LARGE` | Request body exceeds `10mb` parser limit. |
  | `422 Unprocessable Entity` | `VALIDATION_FAILED` | Valid JSON failing Zod schema (non-object, empty array, batch `> 500`, missing `type`). |
  | `503 Service Unavailable` | `SERVICE_UNAVAILABLE` | `onDeliveryResults` handler threw (e.g., Redis down), OR 0 handlers registered, OR `KUMOMTA_WEBHOOK_SECRET` unconfigured — KumoMTA retains batch and retries. |

### 8.3 Internal Read-Only Config Endpoints (Option 1A — Same IP + Bearer Guards, `Cache-Control: no-store`)
- `GET /internal/kumomta/config/domains/:name` → `200 { name, dkimSelector, dkimPrivateKey, sending }` (requires non-null DKIM key + selector) | `404 NOT_FOUND` | `401` | `403` | `422` | `503`.
- `GET /internal/kumomta/config/sending-ips/:address` → `200 { address, poolId, poolKind, enabled, version }` (canonicalized `:address`) | `404 NOT_FOUND` | `401` | `403` | `422` | `503`.

---

## 9. Authentication, Authorization, Security, and Tenant Isolation

- **Startup Env Guards (`src/config/env.ts`):**
  - Reject `MAIL_SERVER_PROVIDER=fake` when `NODE_ENV=production` (matching `mail-server/index.ts`).
  - When `MAIL_SERVER_PROVIDER=real`: require valid `http:`/`https:` `KUMOMTA_BASE_URL`, valid `KUMOMTA_WEBHOOK_SECRET` (`>= 32` decoded bytes, rejected if placeholder/low-entropy in prod), valid non-empty `KUMOMTA_WEBHOOK_ALLOWED_IPS`, paired `KUMOMTA_AUTH_USER` + `KUMOMTA_AUTH_PASSWORD` (if either is set), `KUMOMTA_DEDUPE_TTL_HOURS` (`24..168`), `KUMOMTA_REQUEST_TIMEOUT_MS` (`1000..60000`), and non-empty valid `KUMOMTA_TRUSTED_PROXY_IPS` whenever `KUMOMTA_TRUST_PROXY=true`.
- **DKIM Private Key Protection (`BR-26`):** `mta_domains.dkim_private_key_enc` stored AES-256-GCM encrypted at rest; never stored in Redis, logs, error messages, or template files; loaded strictly in KumoMTA memory (`dkim_key_cache`) over authenticated private-network HTTP/TLS.
- **Zero Body / Attachment / Secret Logging:** Metadata-only logging in `submit`, `ensureDomain`, and `ingestLogRecords`; `LOG_REDACT_PATHS` extended with `text_body`, `html_body`, `key_data`, `kumoPassword`.
- **Header Spoofing Prevention:** Strip `PROHIBITED_CUSTOM_HEADERS` and all `x-mailreal-*` headers from customer `input.headers` before writing authoritative `Message-ID`, `X-MailReal-Message-Id`, `X-MailReal-Tenant-Id`, `X-MailReal-Source-Ip`, `X-MailReal-Pool-Kind`, `X-MailReal-Pool-Id`.
- **Tenant & Pool Isolation (`FR-DLV-03`, `FR-DLV-04`):** `submit` refuses any `sourceIp` in `workspace`/`personal` pools; `DeliveryResultService.apply` verifies `recipient` belongs to locked `send_messages` row and scopes all side effects strictly to `message.tenantId`.

---

## 10. Concurrency, Recovery, Consistency, Locking (`L1` → `L8`), and Retry Strategy

### 10.1 MySQL ↔ Redis Recovery & Consistency Design (Approved Q1 — Option 1A)

**Authoritative Source of Truth:** **MySQL** (`mta_sending_ips`, `mta_domains`, `mta_submission_dedupe`).  
**Redis Role:** Secondary KumoMTA-side fast-path deduplication & per-recipient acceptance receipt store using atomic **`SET mta:kumo:dedupe:<messageId>:<recipientHash> "accepted:<spoolId>" NX EX <ttlSec>`** inside KumoMTA's `http_message_generated` hook (where `<recipientHash> = sha256(normalizedRecipient)` — zero PII, multi-recipient safe). Redis does NOT store `mta_sending_ips` or `mta_domains`.

#### State Machine & Transaction Boundaries (`mta_submission_dedupe`)
```
[absent]
   │  (1) Short TX / single atomic statement BEFORE HTTP call:
   │      INSERT IGNORE INTO mta_submission_dedupe
   │        (message_id, status, attempt_token, recipient_hashes, expires_at, created_at, updated_at)
   │      VALUES (?, 'in_flight', T1, ?, NOW+ttl, NOW, NOW)
   ▼
[in_flight (attempt_token=T1, recipient_hashes=[h1..hN])]
   ├──► (2a) Definitive pre-accept refusal (ECONNREFUSED, HTTP 400/413/422/429/5xx, OR
   │         HTTP 200 with success_count=0 and 0 MAILREAL_DUPLICATE_MESSAGE_ID errors):
   │         └─► Fenced DELETE WHERE message_id=? AND status='in_flight' AND attempt_token=T1 ──► [absent]
   │
   ├──► (2b) Full acceptance (HTTP 200 where success_count + duplicate_count == N):
   │         └─► Fenced UPDATE SET status='accepted', smtp_response=?, expires_at=NOW+ttl, updated_at=NOW
   │             WHERE message_id=? AND status='in_flight' AND attempt_token=T1 ──► [accepted]
   │             (returns deduplicated: success_count === 0)
   │
   ├──► (2c) Partial acceptance (HTTP 200 with 0 < success_count + duplicate_count < N):
   │         └─► Row stays [in_flight] (accepted recipients already hold Redis SET NX EX keys);
   │             throws outcome_unknown so stale retry delivers ONLY the unaccepted recipients
   │             while KumoMTA skips already-accepted recipients via SET NX EX!
   │
   ├──► (2d) Abort / timeout / crash / MySQL failure after HTTP send started:
   │         └─► Row stays [in_flight] (never deleted blindly!)
   │             • MGET Redis for [h1..hN]:
   │               - All N present -> promote MySQL [in_flight] ──► [accepted] (zero duplicate!)
   │               - < N present & row fresh (< 90s) -> throw outcome_unknown (do not overlap)
   │               - < N present & row stale (>= 90s) & Redis healthy -> fenced CAS attempt_token (T1 -> T2)
   │                 and re-POST /api/inject/v1 (KumoMTA SET NX EX skips any already-accepted subset!)
   │               - Redis unavailable -> FAIL CLOSED (throw outcome_unknown; never bypass dedupe!)
   ▼
[accepted (smtp_response, expires_at)]
   └──► Any re-submit while expires_at > NOW(3) returns { smtpResponse, deduplicated: true } directly from MySQL
        (zero KumoMTA HTTP call, zero Redis dependency).
        Pruned only when expires_at < NOW(3) - 1h.
```

#### Explicit Verification of All 7 Failure & Recovery Scenarios

1. **Redis Flush or Data Loss:**
   - `mta_sending_ips` and `mta_domains` live solely in MySQL (read by KumoMTA Lua over internal config endpoints with `<= 30s` in-memory `kumo.memoize` TTL) — completely immune to Redis loss.
   - Already-`accepted` `messageId`s are checked in **MySQL first** before any HTTP call (`deduplicated: true`) — completely immune to Redis loss.
   - `rehydrateDedupeCache(batchSize)` restores `SET mta:kumo:dedupe:<messageId>:<hash> "accepted:mysql" NX EX <remainingSec>` for unexpired MySQL `accepted` rows after an operational Redis flush.
2. **Crash During Submission (All 3 Crash Points):**
   - *Before KumoMTA accepts:* If crash precedes MySQL `INSERT IGNORE` → `absent` (`getSubmissionStatus` → `not_found`, next attempt submits normally). If crash follows `INSERT IGNORE` before HTTP reaches KumoMTA → row stays `in_flight` (`getSubmissionStatus` → `unknown`); once stale (`>= 90s`, past `60s` submit timeout), if Redis is healthy, fenced `attempt_token` CAS retries and succeeds once.
   - *After KumoMTA accepts, before MySQL records `accepted`:* KumoMTA wrote `SET mta:kumo:dedupe:<messageId>:<h_i> "accepted:<spoolId>" NX EX <ttlSec>` for each accepted recipient. `getSubmissionStatus` / retry runs `MGET` across `recipient_hashes`: when all `N` keys exist, MySQL is promoted `in_flight → accepted` and returns `accepted` / `deduplicated: true` (zero duplicate email!).
   - *After MySQL records `accepted`, before caller (`send.jobs.ts`) finalizes `sent`:* `getSubmissionStatus` and direct `submit` retry read MySQL `accepted` directly (surviving even a Redis flush) and finalize `send_messages.status = 'sent'`.
3. **Concurrent Submissions (`messageId` Race):**
   - MySQL `PRIMARY KEY (message_id)` + `INSERT IGNORE` allows strictly one `in_flight` winner (`affectedRows === 1`). Concurrent losers read the row: `accepted` → `deduplicated: true`; fresh `in_flight` (`< 90s`) → `outcome_unknown` (zero HTTP call); stale `in_flight` (`>= 90s`) → fenced `attempt_token` CAS (`affectedRows === 1`) allows strictly one takeover. KumoMTA's atomic Redis `SET NX EX` provides a second independent per-recipient barrier.
4. **Partial Multi-Recipient Failures (Recovery Without Resubmitting Accepted Recipients):**
   - Because KumoMTA's `http_message_generated` executes `SET mta:kumo:dedupe:<messageId>:<recipientHash> "accepted:<spoolId>" NX EX <ttlSec>` per recipient, if a 3-recipient batch accepts 2 recipients and fails 1 (or aborts mid-batch), the 2 accepted recipients already have Redis dedupe keys. On stale retry, KumoMTA rejects those 2 with `MAILREAL_DUPLICATE_MESSAGE_ID` (zero duplicate email!) and delivers only the 3rd recipient; once `success_count + duplicate_count === N`, Node promotes MySQL `in_flight → accepted`.
5. **`getSubmissionStatus` Distinction (`accepted` vs `not_found` vs `unknown`):**
   | MySQL `mta_submission_dedupe` State | Redis `MGET` Over `recipient_hashes` | Returned `SubmissionStatusResult` |
   |---|---|---|
   | `accepted` (unexpired) | *(Not queried)* | `{ status: "accepted", smtpResponse }` |
   | `in_flight` | All `N` recipient keys = `"accepted:..."` | Promotes MySQL → `accepted`; returns `{ status: "accepted", smtpResponse }` |
   | `in_flight` | `< N` keys present OR Redis unreachable | `{ status: "unknown" }` *(conservative; never claims `not_found` while `in_flight`)* |
   | Absent | *(No HTTP request could have been sent before `INSERT IGNORE`)* | `{ status: "not_found" }` |
   | MySQL unavailable / `signal.aborted` | — | Throws `MailServerSubmissionError("outcome_unknown", ...)` |
6. **Retention & Safe Cleanup:**
   - `expires_at = created_at + KUMOMTA_DEDUPE_TTL_HOURS` (`>= 24h`, default `72h`); Redis TTL matches (`ttlHours * 3600`s).
   - `pruneExpiredSubmissionDedupe` deletes only where `expires_at < NOW(3) - 1h` (1-hour clock-skew margin), never reopening the active dedupe window.
7. **Fail-Safe Behavior on MySQL / Redis Outage (Never Silently Bypass):**
   - *MySQL down before HTTP inject:* `submit()` fails closed with `transient_not_accepted` (zero email sent, IP refunded, BullMQ retries).
   - *MySQL down after HTTP `200`:* `submit()` throws `outcome_unknown` (IP kept; `getSubmissionStatus` later reconciles via Redis `MGET` once MySQL recovers).
   - *Redis down during `submit()`:* KumoMTA's `http_message_generated` fails closed on Redis error (HTTP `500`/`503`, zero spool); Node deletes fenced `in_flight` row and throws `transient_not_accepted`. On stale `in_flight` recovery, Node refuses re-injection while Redis is down (`outcome_unknown`).
   - *Redis down during `POST /internal/kumomta/events`:* Returns `503 SERVICE_UNAVAILABLE` so KumoMTA retries.

#### Actual Guarantees & Unavoidable Technical Limitations (Honest Scope)
- **Actual Guarantee:** Strong **at-most-once duplicate prevention across all single-component failures**, concurrent workers, mid-flight aborts, multi-recipient partial failures, and Redis flushes of already-accepted messages within `KUMOMTA_DEDUPE_TTL_HOURS`. **Does NOT claim mathematical 100% exactly-once across simultaneous multi-component failures.**
- **Documented Unavoidable Uncertainty Windows:**
  1. *Simultaneous double-failure (Crash after KumoMTA accept before MySQL `accepted` + full Redis data loss before recovery):* MySQL holds stale `in_flight` and empty Redis lacks per-recipient receipts; stale retry (`>= 90s`) could re-inject to KumoMTA (degrading to at-least-once in that double-failure case). Mitigated operationally by Redis AOF (`appendonly yes`, `appendfsync everysec`).
  2. *KumoMTA internal hook-to-spool crash window:* Writing Redis `SET NX EX` inside `http_message_generated` before disk spool commit guarantees fail-closed on Redis outage, with a millisecond at-most-once bias if `kumod` crashes between Redis write and spool fsync.
  3. *Dedupe horizon vs. 31-day reconciler window:* `KUMOMTA_DEDUPE_TTL_HOURS` (`72h` default, `168h` max) is shorter than `send.jobs.ts`'s 31-day reconciler window (pre-existing documented limitation in `KNOWN_LIMITATIONS_AND_RISKS.md`).

### 10.2 Locking (`L1` → `L8`) & Other Invariants
- `setSendingIp` CAS locks only `mta_sending_ips` by PK (`SELECT version ... FOR UPDATE` in short TX; never combined with `L1`–`L8`).
- `ensureDomain` / `setDomainSending` execute single-row atomic upserts on `mta_domains` (never combined with `L1`–`L8`).
- No MySQL lock is ever held across KumoMTA HTTP calls.
- Node `submit()` checks MySQL `mta_domains.sending_state` and `mta_sending_ips.enabled` synchronously before calling `/api/inject/v1`, so `setDomainSending("off")` and IP disables take effect **immediately** for new Send jobs regardless of KumoMTA Lua's `<= 30s` `kumo.memoize` TTL.

---

## 11. Error Handling, Logging, and Background-Job Behavior

- **`submit` Error Mapping:**
  - Invalid input → `MailServerValidationError`.
  - Domain `sending_state = 'off'`, unprovisioned DKIM key, disabled/unregistered/non-Send `sourceIp`, `ECONNREFUSED`, MySQL pre-HTTP outage, KumoMTA HTTP `5xx`/`429`/`408`/`401`/`403`, or HTTP `200` `success_count=0 & duplicate_count=0` with `4xx` error → `MailServerSubmissionError("transient_not_accepted", ...)`.
  - KumoMTA HTTP `400`/`413`/`422` or HTTP `200` `success_count=0 & duplicate_count=0` with `5xx` error → `MailServerSubmissionError("permanent_rejected", ..., smtpCode)`.
  - `AbortSignal` abort, HTTP timeout/reset after send started, concurrent fresh `in_flight`, partial multi-recipient acceptance (`0 < accepted+dup < N`), Redis unavailable during stale `in_flight` takeover, or MySQL failure after HTTP `200` → `MailServerSubmissionError("outcome_unknown", ...)`.
- **Logging:** Strictly metadata-only (`kumomta_submit_accepted`, `kumomta_submit_deduplicated`, `kumomta_submit_failed`, `kumomta_dedupe_reconciled`, `kumomta_ingest_processed`, `kumomta_ingest_failed`). Zero body/attachment/secret logging.

---

## 12. Automated Testing Strategy

All Stage 2 tests execute **offline** (zero external network calls, zero DB/Redis mutations):

1. **`src/integrations/mail-server/kumomta/kumomta.mapper.test.ts`:**
   - Injection payload construction: `from`, `to`, `cc`, `bcc` (never in headers, present in `recipients`), `replyTo`, `subject`, `html`, `text`, Base64 attachments, reserved + `x-mailreal-*` header stripping, `Message-ID: <messageId@fromDomain>`, `X-MailReal-Message-Id`, VERP `b+<messageId>@bounce.<fromDomain>`, `template_dialect: "Static"`, `canonicalIp` IPv4/IPv6 parity.
   - Log record mapping for all 7 types (`Delivery`, `Bounce`, `OOB`, `TransientFailure`, `Delayed`, `Feedback`, conditional `Expiration`):
     - Conservative hard vs soft bounce classification (`InvalidRecipient`/`BadDomain`/`InactiveMailbox`/`NoSuchUser` hard; `QuotaIssues`/`MailboxFull`/`SpamBlock`/`PolicyRelated`/`ContentRelated`/`RateLimited`/4xx soft; `Uncategorized` `5.1.x`/`550` hard vs `5.2.2`/`550 policy` soft).
     - Conditional `Expiration`: maps to `bounced (soft)` ONLY when `type === "Expiration"` + valid UUID `messageId` + valid recipient(s); uncorrelatable `Expiration` safely ignored with zero fabricated Bounce.
     - Multi-recipient `recipient: string[]` fan-out, `<...>` bracket stripping, `OOB` VERP correlation, `Feedback` ARF correlation, `smtpResponse` formatting & `65_535`-char cap, deterministic byte-exact `resultId`, `Reception`/`AdminBounce` ignored.
2. **`src/integrations/mail-server/kumomta/kumomta.mail-server.test.ts` (real local `node:http` Fake KumoMTA Server):**
   - Full `POST /api/inject/v1` wire-level verification (single & multi-recipient `to`/`cc`/`bcc`).
   - All Q1 recovery/consistency scenarios:
     - Sequential & `Promise.all` concurrent duplicate `submit(messageId)` → strictly 1 HTTP call, `deduplicated: true`.
     - Multi-recipient injection succeeds on all recipients (proving per-recipient Redis `SET NX EX` does not self-collide) and partial failure recovery delivers ONLY missing recipients without duplicating already-accepted ones.
     - Redis flush after MySQL `accepted` → still returns `deduplicated: true` without calling KumoMTA; `rehydrateDedupeCache()` restores per-recipient Redis keys.
     - Crash Sub-case 2B (MySQL `in_flight` + all Redis `MGET` keys present) → `getSubmissionStatus` & retry `submit` reconcile MySQL → `accepted` with zero duplicate injection.
     - Crash Sub-case 2A-ii (stale `in_flight`, Redis healthy & absent) → fenced `attempt_token` CAS takeover succeeds; KumoMTA `MAILREAL_DUPLICATE_MESSAGE_ID` reconciles to `accepted`.
     - Redis unavailable during stale `in_flight` → fails closed (`outcome_unknown`); MySQL unavailable before HTTP → fails closed (`transient_not_accepted`).
     - `pruneExpiredSubmissionDedupe` preserves unexpired rows and prunes only `expires_at < NOW - 1h`.
   - Post-start abort (`AbortController`) → `MailServerSubmissionError("outcome_unknown")`.
   - `setSendingIp`/`getSendingIp` CAS permutations, IPv6 canonicalization, disabled/unregistered/workspace-pool IP refusal, `ensureDomain` + `setDomainSending` in BOTH call orders (`setDomainSending` before `ensureDomain` and after) + `removeDomain`, out-of-scope `MailServerNotSupportedError`, log-spy redaction proof, `envSchema` validation tests.
3. **`src/modules/send/events/kumomta-ingest.routes.test.ts`:**
   - Direct mode (`KUMOMTA_TRUST_PROXY=false`): ignores spoofed `X-Forwarded-For`, enforces `req.socket.remoteAddress` CIDR allowlist (`403`).
   - Trusted-proxy mode (`KUMOMTA_TRUST_PROXY=true`): rejects untrusted TCP peer forging `X-Forwarded-For` (`403`); accepts trusted proxy peer with rightmost allowlisted client IP (`200`).
   - Auth (`401`), unconfigured secret (`503`), 0 registered `onDeliveryResults` handlers (`503`), malformed JSON (`400`), schema-invalid payload / batch `> 500` (`422`), single & batch `200 { received, enqueued, ignored }`, handler/Redis failure (`503`).
   - Internal config endpoints (`GET /internal/kumomta/config/domains/:name`, `/sending-ips/:address`): IP allowlist, Bearer auth, `Cache-Control: no-store`, `404` when unprovisioned or missing DKIM key, `200` when provisioned.
   - End-to-end mocked pipeline: KumoMTA `Bounce` (`InvalidRecipient`) → `POST /internal/kumomta/events` → `DeliveryResultService.apply` → `bounced (hard)`, `suppressions` insert, `send.event_created` outbox, `send_health_daily` increment; correlatable `Expiration` → `bounced (soft)` with zero suppression insert.
4. **Offline Stage 2 Verification Commands:** `npx prisma validate`, `npm run check:circular`, `npm run lint`, `npm run typecheck`, targeted + existing Jest suites including `src/apps/route-guards.test.ts`.

---

## 13. Documentation & Reference Template Deliverables (Stage 2)

1. **`infra/kumomta/` Reference Templates (Approved Q4 — Option 4A):**
   - `init.lua` (implementing private `start_http_listener` with `trusted_hosts`/auth, `http_message_generated` with per-recipient Redis `SET NX EX` dedupe + authenticated internal domain/IP lookup + `kumo.dkim.rsa_sha256_signer` + egress routing + stripping internal headers, `get_egress_source`, `get_egress_pool`, `iana.toml` bounce classifier, OOB/FBL, and `log_hooks:new_json` posting to `/internal/kumomta/events` with Bearer auth), `shaping.toml`, `docker-compose.kumomta.yml`, `README.md`.
   - Zero real secrets/keys/IPs; explicitly labeled as declarative reference templates (not a production-readiness claim) with full Ops review checklist (`BR-26` Egypt hosting, static IPs + PTR + port 25, `_spf.mailreal.eg` & `bounce.mailreal.app`, private TLS, Nginx `/internal/*` block, Redis AOF + ACLs, pinned KumoMTA image tag & `iana.toml` path, live `Expiration` log-record spot check, initial `mail.ensure-domain` backfill for pre-existing verified Send domains).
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
3. **KumoMTA Types, Mapper, MySQL+Redis State Store & Adapter:**
   - Implement `kumomta.types.ts`, `kumomta.mapper.ts`, `kumomta.state-store.ts`, `kumomta.mail-server.ts`, and wire `src/integrations/mail-server/index.ts`.
4. **Internal Ingest & Config Endpoints + `src/apps/api.ts` Wiring:**
   - Implement `kumomta-ingest.schemas.ts`, `kumomta-ingest.routes.ts`, export in `src/modules/send/index.ts`, mount `/internal` in `src/apps/api.ts`, and register `mailServer.onDeliveryResults(deliveryResultService.enqueue)` inside `startApiServer()`.
5. **Declarative Reference Templates (`infra/kumomta/`):**
   - Author `init.lua`, `shaping.toml`, `docker-compose.kumomta.yml`, `README.md`.
6. **Tests & Offline Verification:**
   - Author all 3 test suites and run `npx prisma validate`, `npm run check:circular`, `npm run lint`, `npm run typecheck`, and Jest suites.
7. **Documentation & Postman Collection:**
   - Update Postman (JSON-validated), API docs, project-context docs, PR doc, implementation report, and handoff; stop before Pre-PR Verification Gate / Stage 3.

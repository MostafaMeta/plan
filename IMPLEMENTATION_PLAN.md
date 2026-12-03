# Send IP Pools, Warm-up & Blocklist Monitoring — Implementation Plan

**Feature folder:** `AGENT/features/send-ip-pools/`
**Target modules:** `src/modules/send/ip-pools/` (fill the empty stubs) + `src/integrations/dns/` (A-record lookup) + `src/integrations/mail-server/` (sending-IP registration + source IP on submit) + `src/modules/send/send.jobs.ts` (IP choice, warm-up job, blocklist job) + `/admin/v1/send` staff routes
**Stage:** Stage 1 — plan only. No code, schema, migration, seed, Postman, database, Redis, or Git branch change has been made.
**Revision:** Rev. 1 (2026-12-02) — initial plan.

> `AGENT/` is listed in `.gitignore`; this plan file is local only and is not part of any commit.

---

## 1. Scope, Requirements, and Acceptance Criteria

### 1.1 Business goal
Deliverability staff manage separate IP pools so one bad sender cannot hurt the others (FR-DLV-03, FR-DLV-04, FR-PER-17). Every Send message leaves from an IP of the pool that fits the account (UC-06 step 4). New IPs warm up automatically and their daily cap is never exceeded (FR-DLV-08). Every IP and sending domain is checked against public blocklists, with an instant alert to the team (FR-DLV-07, FR-ADM-04, §30).

### 1.2 In scope
1. Migration: `ip_pools`, `ip_addresses`, `blocklist_checks` with hand-written CHECKs, plus seeded shared pools (`send_trial`, `send_trusted`, `workspace`, `personal`).
2. Prisma models, with all three added to `PLATFORM_GLOBAL_MODELS`.
3. Staff API under `/admin/v1/send`: list and create pools, add an IP, change an IP's status or pool, and list IPs (screens 11.5 and 11.7). Every change is audited (FR-ADM-02).
4. MailServer: register sending IPs (idempotent) and pass the chosen source IP on `submit`. Done in the fake adapter and the interface.
5. `DnsResolver.resolveA` in the interface, the public resolver, and the fixture.
6. Daily warm-up job on `maintenance`, idempotent within a UTC day.
7. IP choice in the `send-delivery` worker. It picks only from the right pool and uses an atomic Redis cap. With no capacity, the job is delayed without burning an attempt.
8. Periodic DNSBL job on `maintenance`. It records `blocklist_checks` rows, flips `blocklisted`, and alerts active `deliverability` and `super_admin` staff by email through `notify()`.
9. Catalog seed: `dedicated_ip` add-on with the provisional-price pattern (Q-01).
10. Platform-settings seed: warm-up schedule, blocklist zones, tier→pool map, DNSBL resolvers, and wait delay.

### 1.3 Out of scope / deferred
- The messaging-app channel of FR-ADM-04 (D6).
- Self-service purchase of `dedicated_ip` and billing wiring (D7).
- Staff manual delisting, editing `daily_cap`, deleting pools or IPs, and pausing a domain because it is listed (D14).
- Configuring the real MTA. `MAIL_SERVER_PROVIDER=real` is still not implemented in the repo.
- Retention of `blocklist_checks` (D12).

### 1.4 Acceptance criteria
| # | Criterion | Proven by |
|---|---|---|
| AC-1 | A Send message is submitted only with an IP from the correct pool: the account's dedicated pool if one exists, else the tier-mapped shared pool. The IP id is stored in `send_messages.ip_id` and passed to `MailServer.submit`. | unit tests T-D1…T-D6 |
| AC-2 | No IP ever exceeds its daily cap. Counting is an atomic Redis `INCRBY` then check (with rollback) in one Lua script. With no room, the job is delayed and nothing is sent. | T-D3, T-D7; real-Redis concurrency test in the Pre-PR gate |
| AC-3 | A new IP is `warming`, has `warmup_day = 0`, and `daily_cap = schedule[0]`. The daily job advances each non-blocklisted warming IP by exactly one step per UTC day, and makes it `active` after the last step. | T-W1…T-W5 |
| AC-4 | A scheduled check finds a newly listed IP or domain. The IP gets `blocklisted = true`, the worker stops picking it, and each active `deliverability` or `super_admin` staff member gets one email. A later fully clean check clears the flag. | T-B1…T-B8 |
| AC-5 | Deliverability and super_admin staff manage pools and IPs under `/admin/v1/send`. Every mutation writes `audit_log` in the same transaction. A customer token gets 403, and other staff roles get 403. | T-R1…T-R12 |
| AC-6 | A dedicated pool can be created only for an `enterprise` Send account (§11.2, §12.4). | T-P3 |

---

## 2. Review Findings and BRD / Schema References

### 2.1 Sources reviewed
- **BRD v1.8:**
  - §11.2 tier table. Enterprise gets an "optional dedicated IP".
  - FR-DLV-03, FR-DLV-04, FR-DLV-07, FR-DLV-08, FR-PER-17, FR-ADM-02, FR-ADM-04, UC-06 step 4.
  - §5.2: the "Deliverability" role covers monitoring, pauses, blocklists, IP pools, and the review queue.
  - §12.4: dedicated IP is priced per IP per month, enterprise level, price TBD.
  - §19 risk table: IP warm-up and pool separation.
  - §22: the "IP warm-up plan" deliverable belongs to Operations.
  - §30: DNSBL "periodic automatic check".
- **Schema Lessons:**
  - `send`: `ip_pools`, `ip_addresses`, `blocklist_checks`, `send_messages.ip_id` (lines 4721–4824).
  - `catalog.addons`: the `dedicated_ip` code (line 1180).
- **Schema_Guides/Schema_send:** not in the repository (searched the whole tree and `AGENT/`). I used only the rules quoted in the task description. **Finding F-0.**
- **Architecture:**
  - §4: `send` owns `ip_pools`, `ip_addresses`, and `blocklist_checks`.
  - §13: the maintenance queue runs DNSBL checks. Jobs are safe to run twice and carry IDs only.
  - §14: `DnsResolver` (several public resolvers / fixture) and `MailServer` (admin API / in-memory).
  - §17: alerts for "an IP on a blocklist".
- **Desktop screens:**
  - 11.5 has an IP table with columns IP, pool, status, warm-up day `12 / 30`, and blocklists (`نظيف` / `مُدرج — Spamhaus`).
  - 11.7 is infrastructure. It shows the queue size and has no IP-specific widget.
- **Code (on `origin/main` = `b6454d3`):**
  - `prisma/schema/send.prisma`: `SendMessage.ipId String? @db.Char(36)` already exists. It is a plain column with no FK, on a partitioned table.
  - `src/core/db/tenant-scope.ts`
  - `src/core/auth/permissions.ts`: the `deliverability` and `super_admin` roles already have `deliverability.monitor`, `ip_pools.manage`, and `blocklists.manage`.
  - `src/core/auth/staff-auth.ts`: `requireStaff` returns 403 for a customer token and 401 for no token. `requireStaffCan` is also here.
  - `src/apps/api.ts`: the `staffRouter` chain.
  - `src/apps/worker.ts`: the processor receives the BullMQ `token`.
  - `src/core/queue/{queues,schedules}.ts`
  - `src/modules/send/send.jobs.ts`: `processSendDeliveryJob`, `reconcileSendDelivery`, `withSendSystemLock`.
  - `src/modules/send/emails/email.repository.ts`: claim, finalize, and release, all fenced by `claim_token`.
  - `src/modules/send/tiers/{tier.service,quota-lua}.ts`
  - `src/integrations/dns/*`, `src/integrations/mail-server/*`
  - `src/modules/domains/domains/domains.public.ts`: `evaluateSendable`, `isDomainSendableForTenant`.
  - `src/modules/platform/notifications/{notification.service,notification.tx-helpers}.ts`
  - `src/core/monitoring/alert-sink.ts`
  - `src/modules/identity/audit/*`: `AuditRecordInput.tenantId` can be `null` for platform-level rows.
  - `prisma/seed/{catalog,platform}.seed.ts`
  - `src/modules/catalog/addons/addon-eligibility.ts`, `src/modules/billing/payments/payment.service.ts` (add-on checkout)
  - `prisma/README.md`; migrations `20261201180000_send_customer_webhooks`, `20261122120000_mail_mailbox_settings_delete_options` (error 3823 precedent), `20261102200000_meetings_complete` (`system_locks`).
- **Prior AGENT docs:** every `AGENT/features/*` folder (in particular `send-emails`, `send-deliverability`, and `customer-webhooks`), `AGENT/PR/*`, `AGENT/api/testing/*`, and `AGENT/project-context/*` (MODULE_DEPENDENCIES, BACKGROUND_JOBS_AND_EVENTS, KNOWN_LIMITATIONS_AND_RISKS). No earlier decision about IP pools was found. `send-emails` inserts `ip_id = null`.

### 2.2 Findings (requirement ↔ code cross-check)
| ID | Finding | Impact |
|---|---|---|
| F-0 | `Schema_Guides/Schema_send` is not in the repo. | Its rules are taken verbatim from the task text. No other content can be verified. |
| F-1 | The `src/modules/send/ip-pools/` stubs are empty (0 bytes), and `ip-pool.service.test.ts` holds a single `test.todo`. This matches the task. | Fill them in. |
| F-2 | `DnsResolver` has `resolveTxt`, `resolveMx`, and **`resolveCname` as a required method, not optional** (the task says optional). There is no `resolveA`. | Add a required `resolveA(host): Promise<ResolverAnswer<string[]>[]>`. |
| F-3 | `Domain` has **no `isSendable` column**. Sendability is computed by `evaluateSendable()`: purpose `send` or `both`, status `verified` or `degraded`, `verifiedAt` set, SPF ok, and DKIM ok. | The blocklist job needs a new system-level, keyset-paged lister in `domains.public.ts` that reuses `evaluateSendable`. |
| F-4 | **MySQL error 3823:** a column used in a CHECK cannot have `ON DELETE/UPDATE CASCADE` or `SET NULL`. Domains are hard-deleted (`domainRepository.deleteDomain`). The task's XOR CHECK on `(ip_id, domain_id)` therefore cannot coexist with a cascading FK on `domain_id`, and a RESTRICT FK would make `DELETE /send/domains/:id` fail. | Decision D12. Recommended: keep the CHECK and make `domain_id` a plain column with no SQL FK. This follows the repo precedent in the `20261122120000` migration and `send_messages`. |
| F-5 | The same 3823 rule applies to the `ip_pools` CHECK on `tenant_id`. Prisma's default `ON UPDATE CASCADE` must not be emitted. | The `ip_pools.tenant_id` and `blocklist_checks.ip_id` FKs must be `ON DELETE RESTRICT ON UPDATE RESTRICT`. Tenants are never hard-deleted on main (grep found none), and IPs are retired, not deleted. |
| F-6 | **Spamhaus refuses DNSBL queries that come through public resolvers.** The configured `dns.public_resolvers` (1.1.1.1, 8.8.8.8, 9.9.9.9) get the answer `127.255.255.254`. `127.255.255.252` and `127.255.255.255` are also error codes. Commercial use also requires Spamhaus DQS (a paid key), and Barracuda requires registration. | The real resolver path would never give a valid result. It must not treat `127.255.255.x` as "listed". Decision D5 is a production prerequisite. |
| F-7 | `processSendDeliveryJob` retries by throwing, which consumes BullMQ attempts (5, then `failed`). "Wait for IP capacity" could last until the next UTC day, so it must **not** consume attempts. | Use `job.moveToDelayed(ts, token)` + `throw new DelayedError()` (BullMQ 5.41). The worker already passes `token` (`worker.ts:238`), so `processSendDeliveryJob` must accept it. Decision D9. |
| F-8 | `withSendSystemLock` runs its whole callback **inside** a `db.$transaction`. The blocklist job must make its DNS calls outside any transaction. | The blocklist job cannot use `withSendSystemLock` around DNS work. It uses a Redis lease for single-runner and per-target short transactions (§10). The warm-up job has no external calls, so it can use `withSendSystemLock`. |
| F-9 | `MailServer` has no IP registration method, and `SubmitMessageInput` has no source-IP field. | Add `ensureSendingIp(...)` and `SubmitMessageInput.sourceIp?`. Implement both in `FakeMailServer` and the `mailServer` proxy. |
| F-10 | `createEmailInTx` requires `tenantId` and `userId`. Staff are not `users`, and `StaffUser` has no locale. `notify()` accepts an explicit `to` with no `userId`. | Staff alerts go through `notify()` (as the task says) from a **critical outbox listener**. This gives at-least-once delivery plus a dedupe key, so there is exactly one email per staff member. Locale per D16. |
| F-11 | The catalog seed upserts add-ons with `priceMonthlyPiasters: 0n` and the default `isActive = true`. Add-on checkout accepts any active add-on of the same product. With no eligibility entry, the add-on is unrestricted. | A seeded **active** `dedicated_ip` at 0 EGP could be bought by any active Send subscriber. Recommended: seed it `isActive: false` (D7). This needs an optional `isActive` field on `AddonSeed`. |
| F-12 | Once IP choice is mandatory, **all Send delivery waits until at least one usable IP exists in the mapped pool.** The same applies to dev, fake, and the real-DB `tests/integration/send/**` suites. | Deploy runbook ordering (§14, §10 of the PR). Update the `tests/setup/send-integration-helpers.ts` fixtures to seed an IP. Decision D9 covers the alerting. |
| F-13 | **Parallel unmerged plan `AGENT/features/send-deliverability/` (Rev. 4)** also adds `DnsResolver.resolveA`, mounts `/admin/v1/send`, and edits `processSendDeliveryJob`. Separately, the current working tree is on `feat/send-templates-suppressions` with uncommitted, unmerged work. | Decision D13. This plan defines `resolveA` once, in a way the other plan can reuse. It uses its own router file mounted on the same prefix (Express allows several routers per prefix). It builds from `origin/main`, so the templates work is not included. Whichever branch merges second rebases `send.jobs.ts`. |
| F-14 | `send_messages.ip_id` already exists, and `send-emails` inserts `ip_id = NULL`. No schema change is needed there. | The worker writes it with a claim-fenced `UPDATE`. |
| F-15 | Schema Lessons type `inet` has no MySQL or Prisma equivalent. | `VARCHAR(45)` holds the canonical text form. Validation and normalization use `node:net` (`isIP`). IPv6 is canonicalized to compressed lowercase. DNSBL query names use reversed octets (IPv4) or reversed nibbles (IPv6). |
| F-16 | `ip_addresses` has no `created_at` or step timestamp. "Safe to run twice on the same day" therefore needs a per-day marker that does not change the table (D10). | `system_locks` row `send_ip_warmup:<YYYY-MM-DD>`, inserted in the same transaction as the step. |
| F-17 | On main, no API moves an account to the `enterprise` tier. Tier changes belong to the pending deliverability plan. | The enterprise check reads `send_accounts.tier` under `FOR SHARE` and works with any future tier-change path. |
| F-18 | Redis-only IP counters (as the guide specifies) have no DB floor, unlike the Send quota. Losing Redis data (flush or failover without AOF) resets that day's counts. | Documented as a residual risk (§15). No extra table is proposed, to stay "exactly as schema". |

---

## 3. Confirmed Requirements, Proposed Decisions, and Open Questions

### 3.1 Confirmed (BRD, Schema Lessons, task text)
- Pool kinds are `send_trial`, `send_trusted`, `dedicated`, `workspace`, and `personal`. `tenant_id` is set **iff** `kind = dedicated` (CHECK). `name` is required.
- `ip_addresses`:
  - `address` is unique.
  - CHECKs: `warmup_day ≥ 0` and `daily_cap > 0`.
  - `status` is `warming`, `active`, `paused`, or `retired`.
  - `blocklisted` defaults to `false`.
- `blocklist_checks`:
  - Exactly one of `ip_id` and `domain_id` is set (CHECK).
  - `list_name`, `listed`, and `checked_at` are required.
  - The table is append-only.
- The tables are platform-level (no tenant scope) and are used only by staff routes and system jobs.
- The migration seeds one shared pool each for `send_trial`, `send_trusted`, `workspace`, and `personal`. Send never uses `workspace` or `personal`; they exist for MTA configuration.
- Add IP: `status = warming`, `warmup_day = 0`, `daily_cap = schedule[0]`, then register on the MailServer.
- Warm-up:
  - Runs daily on `maintenance`.
  - Moves only `warming` IPs with `blocklisted = false`, one step per day.
  - The cap comes from `platform_settings` key `send.warmup_schedule`.
  - After the last step the IP becomes `active`.
  - Safe to run twice on the same day.
- Worker:
  - Uses the dedicated pool if one exists; otherwise `trial → send_trial` and `trusted → send_trusted`.
  - Considers only IPs with status `warming` or `active` and `blocklisted = false` whose count today is below the cap.
  - Counts with Redis key `send:ip:{ipId}:{YYYY-MM-DD}`: increment, then check.
  - Saves `ip_id`, passes the IP to the MailServer, and waits and retries when no IP has room.
  - An account with a dedicated pool uses **only** that pool.
- Blocklist:
  - Runs periodically on `maintenance`.
  - Checks every non-retired IP against the IP lists, and every sendable `send` or `both` domain against the domain lists. List names live in `platform_settings`.
  - Writes one row per target and list.
  - DNS calls run outside transactions.
  - A new listing sets `blocklisted = true` and sends an email alert to active `deliverability` and `super_admin` staff through `notify()`. A delisted IP gets `blocklisted = false`. A listed domain triggers the same alert.
- Only an enterprise account can get a dedicated pool. Any other tier is refused.
- `dedicated_ip` add-on with the provisional-price pattern.
- `GET /admin/v1/send/ip-addresses` with `pool` and `status` filters returns address, pool, status, warmup_day, daily_cap, today's count, and the last blocklist result.

### 3.2 Decisions requiring user confirmation (each has a recommendation)

**D1 — Pools for `starter`, and for `enterprise` without a dedicated pool.** BRD FR-DLV-03 names only trial, trusted, and dedicated pools.
- Options:
  - (a) starter → `send_trial`
  - (b) starter → `send_trusted`
  - Independently: enterprise without a dedicated pool → `send_trusted` or `send_trial`.
- **Recommendation:**
  - starter → `send_trial`. Starter has paid and verified a domain, but has **not** shown the 30-day bounce/complaint record that defines `trusted`. Keeping it out of the trusted pool protects that pool.
  - enterprise without a dedicated pool → `send_trusted`. Enterprise requires manual review plus a contract, which is stricter than trusted.
  - Store the map as the platform setting `send.tier_ip_pools = { trial: "send_trial", starter: "send_trial", trusted: "send_trusted", enterprise: "send_trusted" }`. This follows the "config from DB, not hardcoded" rule. Values are validated against the shared kinds. If missing or malformed, the worker fails closed with `CONFIGURATION_ERROR` and the job retries.

**D2 — Warm-up schedule values (§21/§22: owned by Operations).**
- **Recommendation:** seed a **provisional** 30-step schedule, matching screen 11.5's "12 / 30", marked `TODO(ops)` like Q-01: `[50, 100, 150, 250, 400, 600, 800, 1000, 1500, 2000, 3000, 4000, 5000, 6500, 8000, 10000, 12500, 15000, 17500, 20000, 25000, 30000, 35000, 40000, 45000, 50000, 60000, 70000, 85000, 100000]`.
- Semantics:
  - `daily_cap = schedule[warmup_day]`.
  - When a step would move past the last index, the IP becomes `active` and keeps `daily_cap = schedule[last]`.
  - Validation: a non-empty array of positive integers. If malformed, fail closed.
  - Operations can change the setting at any time. Later steps read the new values. An IP whose `warmup_day` is at or past the new length becomes `active` on its next step.

**D3 — Unit that counts against `daily_cap`.**
- Options:
  - (a) one per message (`INCR`, literal guide wording)
  - (b) one per unique envelope recipient (`INCRBY n`, the same unit as the tier daily limit and `send_usage_daily.sent`)
- **Recommendation: (b).** Receiving providers judge volume per recipient delivery, and a message can carry up to 150 recipients. Edge case: if `n` is larger than every candidate cap, the message waits for a later day with larger caps, and an alert fires. Under either option the task test "cap 2 + three single-recipient messages → third waits" holds.

**D4 — Blocklist check interval.**
- **Recommendation:** hourly at minute 35 (`35 * * * *`), off the busy `:00` and `:20` ticks.
- Query volume per day: (IPs × IP lists + sendable domains × domain lists) × 24.

**D5 — DNSBL resolver, result interpretation, and commercial use (F-6).**
- **Recommendation:**
  1. New setting `send.dnsbl_resolvers`: an IPv4 list of **non-public** recursive resolvers (for example a local Unbound). It is used by a dedicated `PublicDnsResolver` instance for DNSBL only, so domain verification stays unchanged. It is seeded as `[]`. If empty with `DNS_RESOLVER=public`, the job skips the check, logs, and raises a deduplicated `send_dnsbl_misconfigured` alert. Fixture mode ignores the setting.
  2. Interpretation per list and target:
     - **listed** when any resolver returns an A record in `127.0.0.0/8` outside `127.255.255.0/24`. For DBL, `127.0.1.255` means "IP queried as a domain" and is an error.
     - **not listed** when no resolver lists it and at least one returns a clean `not_found` (NXDOMAIN).
     - **inconclusive** when every answer is an error or a `127.255.255.x` code.
     - Inconclusive results **write no row** (`listed` is NOT NULL and has no "unknown") and never change `blocklisted`. They are logged and raise an alert deduplicated per hour.
  3. **Business/legal prerequisite:** Spamhaus DQS or another commercial-use arrangement, and Barracuda registration, before production use. Listed in the PR's deployment checklist.

**D6 — Messaging-app channel of FR-ADM-04.** There is no messaging-app integration (Slack, WhatsApp, Telegram) anywhere in `src/integrations`.
- **Recommendation:** deferred to a follow-up. Email via `notify()` plus a structured `alertSink.sendAlert` (`send_ip_blocklisted` / `send_domain_blocklisted`, severity `critical`) are implemented now. `alertSink` is the existing hook where a messaging-app sink can be added later without changing callers.

**D7 — How a `dedicated_ip` purchase reaches Send.**
- **Recommendation:**
  - Manual flow for now. §11.2 says enterprise requires "manual review + contract". Staff create the dedicated pool and add IPs after the contract.
  - The `dedicated_ip` add-on is seeded as a catalog placeholder: `product = send`, `unit = per_unit`, `priceMonthlyPiasters = 0n` with the `TODO(Q-01)` comment, and **`isActive = false`** so it cannot be bought for free (F-11).
  - No billing listener is added.
  - Alternative (not recommended now): a `billing.addon_purchased` listener that alerts deliverability staff to provision.

**D8 — Which pool kinds staff can create, and how many dedicated pools per tenant.**
- Options:
  - (a) staff create any kind, and the worker uses the union of all pools of the mapped kind
  - (b) the shared kinds are singletons seeded by the migration, and `POST /ip-pools` accepts only `kind = dedicated`
- **Recommendation: (b)**, plus **at most one dedicated pool per tenant**, enforced by `UNIQUE (tenant_id)`. MySQL allows multiple NULLs, so the shared pools are unaffected. This matches "the account's own dedicated pool", needs no extra column, and removes any ambiguity about which shared pool to use.

**D9 — Wait policy when no IP has room (F-7, F-12).** Without capacity, the worker releases its claim (`sending → queued`, fenced), calls `job.moveToDelayed(..., token)`, and throws `DelayedError`. No attempt is consumed. Reconcile Pass 1 already skips jobs in the `delayed` state.
- **Recommendation for the delay:**
  - Eligible IPs exist but are all at their cap: wait until the next UTC midnight plus random jitter of 0–300 s.
  - No eligible IP at all (none, or all paused, retired, or blocklisted): wait for setting `send.ip_capacity_retry_seconds`, seeded at 300.
  - A deduplicated (per pool per hour) `send_ip_pool_exhausted` warning alert goes through `alertSink`.
  - No maximum wait. The message stays `queued`, which is the customer-visible status.
  - If `token` is missing (non-worker caller), fall back to the existing retryable-failure path.

**D10 — Warm-up idempotency without a schema change (F-16).**
- Options:
  - (a) **Recommended:** one transaction that runs `INSERT IGNORE INTO system_locks (name) VALUES ('send_ip_warmup:<UTC day>')`. If `affectedRows = 0`, the job already ran today and skips. Otherwise it locks the eligible IPs `FOR UPDATE` (ordered by id), steps them, and commits. The bulk is atomic, so a crash rolls back both the marker and the steps. The tables stay exactly as the schema.
  - (b) Add `ip_addresses.warmup_advanced_on DATE NULL` for per-row idempotency. This deviates from "exactly as schema".
- Known edge under both options: an IP added just before the run gets a short day 0. Its cap is still respected.

**D11 — IP status transitions and moves between pools.**
- **Recommendation:** `PATCH /ip-addresses/:id` accepts:
  - `action: "pause"`: `warming | active → paused`.
  - `action: "resume"`: `paused → warming` if `warmup_day` is before the last step, else `active`. Warm-up does not advance while paused.
  - `action: "retire"`: any non-retired status → `retired`. This is terminal.
  - `poolId`: move a non-retired IP to another pool. Warm-up state and today's Redis counter are kept, because the counter is keyed by IP. A retired IP cannot move or resume (409).
- `blocklisted` is not editable here (D14).

**D12 — FKs and the 3823 conflict (F-4, F-5), plus `blocklist_checks` growth.**
- **Recommendation:**
  - `blocklist_checks.domain_id` is a **plain `CHAR(36)` column with no SQL FK** and is documented in `prisma/README.md`. The history survives a domain's deletion, which honours "append-only". Rows for deleted domains are simply never matched again.
  - `blocklist_checks.ip_id`: FK to `ip_addresses`, `ON DELETE RESTRICT ON UPDATE RESTRICT`.
  - `ip_pools.tenant_id`: FK to `tenants`, `RESTRICT/RESTRICT`.
  - `ip_addresses.pool_id`: FK to `ip_pools`, `RESTRICT/RESTRICT`.
  - Retention: none in this task. Row growth is estimated in §15, and a follow-up is proposed.

**D13 — Coordination with the parallel `send-deliverability` plan and the unmerged templates branch (F-13).**
- **Recommendation:**
  - The feature branch is cut from `origin/main` as usual, so the templates work is not included.
  - `resolveA` is defined here with the generic signature `resolveA(host): Promise<ResolverAnswer<string[]>[]>`, which that plan's URIBL check can reuse unchanged.
  - Staff routes live in `ip-pools/ip-pool.routes.ts`, exported as `adminIpPoolRoutes` and mounted with `staffRouter.use("/send", adminIpPoolRoutes)`. A second `/send` router from the other plan can coexist.
  - The IP-selection change in `processSendDeliveryJob` is kept as one well-contained block (step 3c, after the lease gate and before submit) to keep rebasing easy.

**D14 — Effects of a listing.**
- **Recommendation as stated in the task:**
  - A listed **domain** only triggers an alert. Sending is not blocked, and domains have no flag.
  - An IP counts as "delisted" (`blocklisted → false`) only when **every** configured IP list gave a conclusive "not listed" in the current run. If any list is still listed, or a list was inconclusive while the IP is currently flagged, the flag stays.
  - Staff cannot manually clear `blocklisted` in this task.

**D15 — Mail-server registration timing (F-9).**
- **Recommendation:** the staff transaction writes an outbox event `send.ip_address_changed { ipId }` (on add, status change, and pool move). A worker listener enqueues a job `send-ip-sync` (jobId `send-ip-sync:<ipId>:<outboxId>`) on `provisioning`. The job reads the fresh row and calls `mailServer.ensureSendingIp({ address, poolId, poolKind, enabled: status ∈ {warming, active} && !blocklisted })`. That call is idempotent and retried with backoff. The blocklist job emits the same event when `blocklisted` flips.
- Residual: an IP can be picked a few seconds before the MTA has it. The fake adapter accepts this. A real adapter must define its behaviour; flagged `[REAL-MS]`.

**D16 — Staff alert locale.** `StaffUser` has no locale.
- **Recommendation:** render in `ar` (the platform default per CLAUDE.md), with the bilingual subject pattern used by other templates. Alternative: send `en`.

**D17 — Audit of system (job) changes.**
- **Recommendation:**
  - FR-ADM-02 covers staff actions, so every staff mutation is audited (§9).
  - The blocklist job also records system-actor audit rows (`send.ip_blocklisted` and `send.ip_delisted`, `tenantId: null`) inside its transaction, because they change what the worker can use.
  - Warm-up steps are **not** audited (deterministic and high-volume). They are logged with pino.

### 3.3 Unresolved questions
D1–D17 above. No other material ambiguity was found.

---

## 4. Existing Functionality to Reuse

| Need | Reuse |
|---|---|
| Staff auth and RBAC | `requireStaff` (router-level plus per-route), `requireStaffCan("deliverability.monitor" \| "ip_pools.manage")` from `core/auth/staff-auth.ts`. The matrix already grants these to `deliverability` and `super_admin`. |
| Validation | `validate({ body, query, params })` with `.strict()` Zod schemas. Pagination: `?limit&cursor` → `{ items, nextCursor }` (`core/http/pagination.ts` conventions). |
| Audit | `auditService.record(tx, ctx, { action, targetType, targetId, before, after, tenantId })` via `modules/identity/index.ts`. Staff on platform rows use `tenantId: null`, and on a dedicated pool use `tenantId: <pool.tenantId>`. |
| Settings | `getSetting` from `modules/platform/index.js`. |
| Notifications | `notify({ templateKey, channel: "email", to, locale, vars, dedupeKey })`, plus the `SEED_NOTIFICATION_TEMPLATES` seeding pattern. |
| Outbox and events | `outbox.add(tx, ...)`, `eventBus.subscribeCritical(...)` in `send.events.ts`, `DomainEvents` in `core/events/events.ts`. |
| Single-runner lock | `withSendSystemLock` (warm-up only, F-8). |
| Redis and Lua | `redisConnection`, the key/TTL conventions and `defineCommand`/`eval` pattern from `tiers/quota-lua.ts` (48 h TTL). |
| UTC day | `utcDay()` from `events/event.service.ts`. |
| Domain sendability | `evaluateSendable` (private in `domains.public.ts`), reused by a new exported keyset lister in the same file. |
| DNS | `PublicDnsResolver` (with its options for the dedicated DNSBL instance), the `FixtureDnsResolver` override and error patterns. |
| MailServer | `mailServer` proxy, `FakeMailServer`, and the provisioning-queue job pattern (`mail.jobs.ts`). |
| Worker claim fencing | `claimMessageForDelivery`, `releaseClaimToQueued`, and `finalizeClaimedMessageWithEvent`. A new fenced `assignIpToClaimedMessage` follows the same SQL shape. |
| Errors | `AppError`, `error-codes.ts`, and `messages.{en,ar}.ts`. Existing codes reused: `NOT_FOUND`, `SEND_ACCOUNT_NOT_FOUND`, `CONFIGURATION_ERROR`, `FORBIDDEN`, `UNAUTHORIZED`, `VALIDATION_FAILED`. |

---

## 5. Files to Create / Modify

### 5.1 Create
| File | Responsibility |
|---|---|
| `prisma/migrations/20261203120000_send_ip_pools_blocklist/migration.sql` | Creates the 3 tables, enums (MySQL `ENUM`), CHECKs, UQ indexes, RESTRICT FKs, and seeds 4 shared pools (`UUID()`). Prepared only. |
| `src/modules/send/ip-pools/ip-pool.constants.ts` | Job names, Redis key builder `send:ip:{ipId}:{YYYY-MM-DD}`, setting keys, alert names. |
| `src/modules/send/ip-pools/ip-capacity.lua.ts` | Atomic choose-and-reserve Lua script (§10.2), plus refund. |
| `src/modules/send/ip-pools/ip-selection.service.ts` | Worker-side pool resolution and IP choice (`pickIpForMessage`, `refundIpCapacity`). |
| `src/modules/send/ip-pools/warmup.service.ts` | Daily warm-up step (D10). |
| `src/modules/send/ip-pools/blocklist.service.ts` | DNSBL query-name building, answer interpretation (D5), per-target persistence, delist logic, outbox. |
| `src/modules/send/ip-pools/ip-pool.jobs.ts` | `runIpWarmup`, `runBlocklistChecks`, `processIpSyncJob`, plus listeners `send.ip_address_changed` and `send.blocklist_listed`. Kept separate so `send.jobs.ts` does not grow further. Exported via `send.jobs.ts`/`index.ts`. |
| `src/modules/send/ip-pools/ip-pool.routes.test.ts`, `ip-selection.service.test.ts`, `warmup.service.test.ts`, `blocklist.service.test.ts` | Tests (§12). |

### 5.2 Fill (existing empty stubs)
`ip-pool.schemas.ts`, `ip-pool.repository.ts`, `ip-pool.service.ts`, `ip-pool.controller.ts`, `ip-pool.routes.ts`, `ip-pool.service.test.ts`.

### 5.3 Modify
| File | Change |
|---|---|
| `prisma/schema/send.prisma` | Enums `IpPoolKind` and `IpAddressStatus`; models `IpPool`, `IpAddress`, `BlocklistCheck` (no relation for `domainId`); doc comments for the CHECKs. |
| `prisma/schema/identity.prisma` | Back-relation `Tenant.ipPools IpPool[]`. |
| `prisma/README.md` | Document the CHECKs, RESTRICT FKs (3823 rationale), plain `domain_id`, and the migration seed. |
| `prisma/seed/platform.seed.ts` | Settings: `send.warmup_schedule`, `send.blocklist_ip_lists` (`["zen.spamhaus.org","b.barracudacentral.org"]`), `send.blocklist_domain_lists` (`["dbl.spamhaus.org"]`), `send.tier_ip_pools`, `send.dnsbl_resolvers` (`[]`), `send.ip_capacity_retry_seconds` (300). Email templates `send.ip_blocklisted` and `send.domain_blocklisted` (ar + en). |
| `prisma/seed/catalog.seed.ts` | `dedicated_ip` add-on (D7). `AddonSeed.isActive?` (default true for existing add-ons, so their behaviour is unchanged). |
| `src/core/db/tenant-scope.ts` | Add `"IpPool"`, `"IpAddress"`, `"BlocklistCheck"` to `PLATFORM_GLOBAL_MODELS`. |
| `src/core/errors/{error-codes,messages.en,messages.ar}.ts` | New codes (§11.1). |
| `src/core/events/events.ts` | `send.ip_address_changed { ipId }` and `send.blocklist_listed { checkId, targetType: "ip"\|"domain", targetId, target, listName, previousCheckId }`. |
| `src/core/queue/schedules.ts` | `send-ip-warmup` (`5 0 * * *`, after UTC midnight) and `send-blocklist-check` (`35 * * * *`, D4) on `maintenance`. |
| `src/integrations/dns/dns-resolver.interface.ts`, `public.resolver.ts`, `fixture.resolver.ts`, `fixture.resolver.test.ts` | `resolveA`. Fixture: `a` map in `dns.json`, `setA`, `setResolverA`, and error overrides (reusing `simulateError`/`setResolverError`). |
| `src/integrations/mail-server/mail-server.interface.ts`, `fake.mail-server.ts`, `index.ts`, `fake.mail-server.test.ts` | `ensureSendingIp(input)`, `SubmitMessageInput.sourceIp?: string`. The fake records registered IPs and the `sourceIp` of each submit, rejects (`MailServerValidationError`) a `sourceIp` registered as disabled, and is cleared by `reset()`. |
| `src/modules/send/send.jobs.ts` | `processSendDeliveryJob(job, deps, token?)`: step 3c IP choice, fenced `ip_id` write, `sourceIp` on submit, refund on definitive non-acceptance, `DelayedError` wait (D9). New deps: `pickIp`, `refundIp`. |
| `src/modules/send/emails/email.repository.ts` | `assignIpToClaimedMessage(id, tenantId, createdAt, claimToken, ipId)`: `UPDATE send_messages SET ip_id = ? WHERE … AND status = 'sending' AND claim_token = ?`. |
| `src/modules/send/send.events.ts` | Critical listeners: `send.ip_address_changed` → enqueue `send-ip-sync`; `send.blocklist_listed` → staff alert emails. |
| `src/modules/send/index.ts` | Export `adminIpPoolRoutes`, job processors, and constants. |
| `src/apps/api.ts` | `staffRouter.use("/send", adminIpPoolRoutes)` (after `requireStaff`). |
| `src/apps/worker.ts` | Pass `token` to `processSendDeliveryJob`. Dispatch `send-ip-warmup` and `send-blocklist-check` (maintenance) and `send-ip-sync` (provisioning). |
| `src/modules/identity/identity.public.ts` | `findActiveStaffByRoles(roles): Promise<Array<{ id, email }>>`. |
| `src/modules/domains/domains/domains.public.ts` (+ `domains/index.ts` export) | `listSendableSendDomainsForBlocklist(afterId, limit): Promise<Array<{ id, tenantId, name }>>`. Keyset by id over `purpose IN ('send','both')` with SPF/DKIM records, filtered by `evaluateSendable`. |
| `tests/setup/send-integration-helpers.ts` (+ its test) | Seed a usable `send_trial` IP for the real-DB send suites (F-12). Seeding stays behind the existing local-DB guard. |
| `AGENT/project-context/*`, `AGENT/api/testing/api-inventory.md`, `docs/postman/Mail-Real all team.postman.json` | Docs (§13). |

---

## 6. Integrations and Dependencies

- **Import direction (no new cycles; `npm run check:circular` must stay at 0):**
  - `send/ip-pools` → `platform` (`getSetting`, `notify`)
  - `send/ip-pools` → `identity` (`auditService`, `findActiveStaffByRoles`)
  - `send/ip-pools` → `domains` (`listSendableSendDomainsForBlocklist`)
  - `send/ip-pools` → `integrations/dns`, `integrations/mail-server`
  - `send/ip-pools` → `send/tiers` (tier read)
  - `send.jobs.ts` → `ip-pools/ip-selection.service.ts`
  - `ip-pools` never imports `send.jobs.ts`.
  - `domains` and `identity` do not import `send`.
- **Outbox/event flow:** staff transaction or blocklist transaction → `outbox_events` → worker relay → `send.events.ts` critical listener → BullMQ (`provisioning`) or `notify()`.
- **External:** DNSBL zones via the dedicated resolver (D5). MailServer is fake only (the real one is not implemented on main).

---

## 7. Database and Prisma Schema Changes (prepared in Stage 2, never applied there)

### 7.1 Migration SQL (sketch)
```sql
CREATE TABLE `ip_pools` (
  `id` CHAR(36) NOT NULL,
  `kind` ENUM('send_trial','send_trusted','dedicated','workspace','personal') NOT NULL,
  `tenant_id` CHAR(36) NULL,
  `name` VARCHAR(100) NOT NULL,
  PRIMARY KEY (`id`),
  UNIQUE INDEX `ip_pools_tenant_id_uq` (`tenant_id`),            -- D8: ≤1 dedicated pool per tenant
  INDEX `ip_pools_kind_idx` (`kind`),
  CONSTRAINT `ip_pools_dedicated_tenant_chk` CHECK ((`kind` = 'dedicated') = (`tenant_id` IS NOT NULL)),
  CONSTRAINT `ip_pools_name_chk` CHECK (CHAR_LENGTH(TRIM(`name`)) > 0)
) DEFAULT CHARACTER SET utf8mb4 COLLATE utf8mb4_0900_ai_ci;

CREATE TABLE `ip_addresses` (
  `id` CHAR(36) NOT NULL,
  `pool_id` CHAR(36) NOT NULL,
  `address` VARCHAR(45) NOT NULL,
  `warmup_day` INT NOT NULL DEFAULT 0,
  `daily_cap` INT NOT NULL,
  `status` ENUM('warming','active','paused','retired') NOT NULL DEFAULT 'warming',
  `blocklisted` BOOLEAN NOT NULL DEFAULT false,
  PRIMARY KEY (`id`),
  UNIQUE INDEX `ip_addresses_address_uq` (`address`),
  INDEX `ip_addresses_pool_status_idx` (`pool_id`, `status`, `blocklisted`),
  INDEX `ip_addresses_status_idx` (`status`, `blocklisted`, `id`),
  CONSTRAINT `ip_addresses_warmup_day_chk` CHECK (`warmup_day` >= 0),
  CONSTRAINT `ip_addresses_daily_cap_chk` CHECK (`daily_cap` > 0)
) ...;

CREATE TABLE `blocklist_checks` (
  `id` BIGINT NOT NULL AUTO_INCREMENT,
  `ip_id` CHAR(36) NULL,
  `domain_id` CHAR(36) NULL,                 -- plain column, NO FK (D12 / error 3823 / domain hard-delete)
  `list_name` VARCHAR(253) NOT NULL,
  `listed` BOOLEAN NOT NULL,
  `checked_at` DATETIME(3) NOT NULL,
  PRIMARY KEY (`id`),
  INDEX `blocklist_checks_ip_list_id_idx` (`ip_id`, `list_name`, `id`),
  INDEX `blocklist_checks_domain_list_id_idx` (`domain_id`, `list_name`, `id`),
  CONSTRAINT `blocklist_checks_one_target_chk` CHECK ((`ip_id` IS NULL) <> (`domain_id` IS NULL))
) ...;

ALTER TABLE `ip_pools` ADD CONSTRAINT `ip_pools_tenant_id_fkey` FOREIGN KEY (`tenant_id`) REFERENCES `tenants`(`id`) ON DELETE RESTRICT ON UPDATE RESTRICT;
ALTER TABLE `ip_addresses` ADD CONSTRAINT `ip_addresses_pool_id_fkey` FOREIGN KEY (`pool_id`) REFERENCES `ip_pools`(`id`) ON DELETE RESTRICT ON UPDATE RESTRICT;
ALTER TABLE `blocklist_checks` ADD CONSTRAINT `blocklist_checks_ip_id_fkey` FOREIGN KEY (`ip_id`) REFERENCES `ip_addresses`(`id`) ON DELETE RESTRICT ON UPDATE RESTRICT;

INSERT INTO `ip_pools` (`id`, `kind`, `tenant_id`, `name`) VALUES
  (UUID(), 'send_trial',   NULL, 'Send trial'),
  (UUID(), 'send_trusted', NULL, 'Send trusted'),
  (UUID(), 'workspace',    NULL, 'Workspace'),
  (UUID(), 'personal',     NULL, 'Personal');
```
- **Collation:** I will match `tenants.id` exactly (verified against the latest collation-normalization migration in Stage 2) so the FK is valid.
- **Append-only `blocklist_checks`:** the application never issues UPDATE or DELETE against it. No DB trigger, consistent with `audit_log`.
- I will inspect `prisma migrate diff` output, if it is used offline, so that the hand-written CHECKs and RESTRICT actions are not lost. The real `migrate` is gated.

### 7.2 Prisma models (sketch)
`IpPool { id, kind IpPoolKind, tenantId String? @unique(map:"ip_pools_tenant_id_uq"), name, tenant Tenant? @relation(onDelete: Restrict, onUpdate: Restrict), addresses IpAddress[] }`.
`IpAddress { id, poolId, address @unique, warmupDay @default(0), dailyCap, status @default(warming), blocklisted @default(false), pool IpPool @relation(Restrict/Restrict), checks BlocklistCheck[] }`.
`BlocklistCheck { id BigInt autoincrement, ipId String?, domainId String?, listName, listed, checkedAt, ip IpAddress? @relation(Restrict/Restrict) }`. `domainId` has no relation.

### 7.3 Not changed
`send_messages` (`ip_id` already exists, still a plain column), `domains`, `send_accounts`.

---

## 8. API Endpoints and Validation

All routes are mounted at `/admin/v1/send` on `staffRouter`, after router-level `requireStaff`. Each route also declares `requireStaff` and `requireStaffCan(...)` explicitly, matching `refund.routes.ts` and `admin.routes.ts`. The auth header is `Authorization: Bearer <staff access token>`, and the response envelope is `res.status(..).json({ data })` per the convention.

| Method | Path | Permission | Validation (`.strict()`) | Purpose / audit action |
|---|---|---|---|---|
| GET | `/admin/v1/send/ip-pools` | `deliverability.monitor` | Query: `kind?` (enum), `limit` 1..100 (default 20), `cursor?` | List pools with `ipCount` per status. |
| POST | `/admin/v1/send/ip-pools` | `ip_pools.manage` | Body: `{ kind: "dedicated", tenantId: uuid, name: string 1..100 trimmed }` | Create a dedicated pool. Rejections: tenant without a Send account → 404 `SEND_ACCOUNT_NOT_FOUND`; tier ≠ enterprise → 409 `DEDICATED_IP_REQUIRES_ENTERPRISE`; existing pool → 409 `DEDICATED_POOL_EXISTS`. Audit `staff.send_ip_pool_created` (tenantId = pool tenant). Returns 201. |
| POST | `/admin/v1/send/ip-pools/:poolId/ip-addresses` | `ip_pools.manage` | Params: `{ poolId: uuid }`. Body: `{ address: string }` (IPv4/IPv6 via `net.isIP`, canonicalized; private, loopback, link-local, and reserved ranges are rejected as `VALIDATION_FAILED`). | Add an IP: `warming`, day 0, `daily_cap = schedule[0]`. Duplicate → 409 `IP_ADDRESS_TAKEN`. Unknown pool → 404 `IP_POOL_NOT_FOUND`. Audit `staff.send_ip_added`. Outbox `send.ip_address_changed`. Returns 201. |
| GET | `/admin/v1/send/ip-addresses` | `deliverability.monitor` | Query: `poolId?` uuid, `status?` enum, `limit`, `cursor?` | Screens 11.5/11.7. Each item: `{ id, address, pool: { id, kind, name, tenantId }, status, blocklisted, warmupDay, warmupTotalDays, dailyCap, todayCount, lastBlocklist: { checkedAt, listed, lists: [{ listName, listed, checkedAt }] } \| null }`. `todayCount` comes from Redis `MGET`. If Redis is unavailable, `null` with no failure. |
| PATCH | `/admin/v1/send/ip-addresses/:id` | `ip_pools.manage` | Params: `{ id: uuid }`. Body: `{ action?: "pause"\|"resume"\|"retire", poolId?: uuid }`, at least one field required (`.refine`). | D11 transitions. Errors: invalid transition → 409 `IP_STATUS_TRANSITION_INVALID`; retired → 409 `IP_ADDRESS_RETIRED`; unknown IP → 404 `IP_ADDRESS_NOT_FOUND`; same pool → 409 `IP_POOL_UNCHANGED`. Audits `staff.send_ip_status_changed` and/or `staff.send_ip_moved` with before/after. Outbox `send.ip_address_changed`. |

- Errors common to all routes: 401 `UNAUTHORIZED` (no or invalid token), 403 `FORBIDDEN` (customer token, `support`/`finance`/`sales` staff, or a disabled staff user), 403 `STAFF_PASSWORD_CHANGE_REQUIRED`, 422 `VALIDATION_FAILED` (including unknown fields).
- Cursor: opaque keyset on `id` ASC, per the existing pagination helper.

---

## 9. Authentication, Authorization, Security, Tenant Isolation

- **Staff only.** No customer or public route touches these tables. A customer JWT gets 403 from `requireStaff`. `support`, `finance`, and `sales` get 403 from `requireStaffCan`.
- **Platform tables:** they are in `PLATFORM_GLOBAL_MODELS`. The only tenant-linked field is `ip_pools.tenant_id`, and it is used only in the following places:
  1. Pool creation. The `tenantId` is an explicit staff input and is verified against `send_accounts` (existence and tier) under `FOR SHARE`.
  2. The worker. It resolves the dedicated pool by `message.tenantId`, which comes from the DB row and never from a payload.
- **Job payloads:** carry IDs only (`{ messageId }`, `{ ipId }`). The worker re-reads state at execution time.
- **Secrets:** none are involved. Audit before/after holds addresses and statuses only. Logs never include message content.
- **Input safety:**
  - IPs are validated and canonicalized before any DNS query name is built.
  - DNSBL zone names come from `platform_settings` and are validated as DNS names (`validateDnsName`).
  - All raw SQL uses `Prisma.sql` parameters.
- **Audit (FR-ADM-02):** every staff mutation writes `audit_log` in the same transaction. System blocklist flips are audited too (D17).

---

## 10. Concurrency, Invariants, Locking, Constraints, Retries

### 10.1 Lock order
None of these tables are part of L1–L8, and no L1–L8 row is locked in the same transaction. The local order is **`send_accounts` → `ip_pools` → `ip_addresses` (ascending id)**, plus the `system_locks` marker first in the warm-up transaction.

| Operation | Invariant | Race | Protection |
|---|---|---|---|
| Create dedicated pool | Only enterprise; ≤1 per tenant | Concurrent creates; a concurrent tier change | One transaction: `SELECT tier FROM send_accounts WHERE tenant_id=? FOR SHARE` → validate → INSERT → audit. `UNIQUE(tenant_id)` makes the loser get 409 (P2002 mapped). The CHECK enforces kind/tenant. |
| Add IP | Unique address; valid initial state | Concurrent adds of the same address | `UNIQUE(address)` gives 409. Pool row `FOR SHARE` (exists, and enterprise re-checked for dedicated). `daily_cap > 0` CHECK (schedule validated first). |
| PATCH IP | Valid transition; move target exists | PATCH vs PATCH; PATCH vs warm-up; PATCH vs blocklist flip | One transaction: target pool `FOR SHARE` (if moving) → `ip_addresses FOR UPDATE` → validate the transition on the locked row → UPDATE → audit → outbox. |
| Warm-up | Exactly one step per IP per UTC day; never steps a blocklisted or non-warming IP | Two runs on the same day; concurrent PATCH or blocklist flip | `withSendSystemLock("send_ip_warmup")`. Inside one transaction: `INSERT IGNORE system_locks('send_ip_warmup:<day>')` (0 rows → return) → `SELECT … WHERE status='warming' AND blocklisted=0 ORDER BY id FOR UPDATE` → per-row UPDATE using the locked values. A crash rolls back the marker too. A paused, retired, or blocklisted IP is re-checked under the lock. |
| **IP daily cap** (core invariant, FR-DLV-08) | `count(ip, day) ≤ daily_cap` always | Many workers at once (concurrency 5 × N processes) | One Lua script runs atomically in Redis (§10.2): check, `INCRBY`, and rollback in a single evaluation, so no interleaving is possible. The cap passed in is read from MySQL at pick time. If a cap shrinks mid-day (not possible today; there is no cap-edit endpoint), the stricter value still wins at the next pick. |
| Worker `ip_id` write | Written only by the current claim owner | Stale worker after the lease expired | `UPDATE … WHERE status='sending' AND claim_token=?`. If 0 rows, refund the reservation and stop (ownership lost). |
| Blocklist flip | `blocklisted` reflects the latest conclusive results; one alert per new listing | Overlapping runs; a run vs a PATCH | A Redis lease `SET send:lock:blocklist-check NX PX=<budget>` keeps one runner. DNS runs **outside** transactions. Per IP: one short transaction does `SELECT ip FOR UPDATE` → read the latest row per list (`ORDER BY id DESC LIMIT 1` per list) → INSERT rows → compute → UPDATE `blocklisted` → audit → outbox `send.blocklist_listed` with `previousCheckId`. Domains: the same, without a row lock. Alert dedupe key `bl:{type}:{targetId}:{list}:{previousCheckId\|none}:{staffId}`, so even overlapping runs that read the same previous row send one email. |
| MailServer sync | MTA reflects the latest DB state | Out-of-order events | The job reads the **current** row (not the payload) and calls the idempotent `ensureSendingIp`, so the last run wins with fresh data. |

### 10.2 Capacity Lua (sketch)
- `KEYS` = `send:ip:{ipId}:{day}` for each candidate. Hash tags are not needed because the commands touch several keys, so I will use one hash-tagged prefix `send:ip:{day}:…` to keep Cluster compatibility, matching `quota-lua.ts`.
- `ARGV` = caps…, amount, ttl.
- The script `GET`s all counts, orders candidates by utilization `count/cap` ascending, and for the first where `count + amount ≤ cap` runs `INCRBY` then `EXPIRE` and returns its index. Otherwise it returns `-1` (all full) and the caller distinguishes "no eligible IP" before calling.
- **Refund:** `DECRBY` floored at 0. It runs only when the outcome is definitively *not accepted*: `permanent_rejected`, `MailServerValidationError`, `transient_not_accepted`, ownership lost before submit, or an aborted pre-submit step. On `outcome_unknown` there is **no refund** (conservative: the cap can only be under-used).
- **Retries after `outcome_unknown`:** may reserve again on another IP. The MTA deduplicates by `messageId` (MailServer contract), so at most one email goes out and the count only over-counts. The `ip_id` column is overwritten by the latest attempt.

### 10.3 Retry and idempotency summary
- Delivery wait uses `DelayedError` (no attempt consumed, D9). Other failures keep the existing behaviour.
- Warm-up is idempotent per day (marker). Blocklist re-runs append rows (one per target and list per run, as required). A flip is idempotent on the locked row. Alerts are idempotent via the dedupe key.
- `send-ip-sync` is idempotent (ensure semantics) and retried with the default backoff.
- **Simultaneous-operation tests** (§12) and a real-Redis Lua test (Pre-PR gate).

---

## 11. Errors, Logging, Background Jobs

### 11.1 New error codes (en + ar messages)
- `IP_POOL_NOT_FOUND` (404)
- `IP_ADDRESS_NOT_FOUND` (404)
- `IP_ADDRESS_TAKEN` (409)
- `DEDICATED_IP_REQUIRES_ENTERPRISE` (409)
- `DEDICATED_POOL_EXISTS` (409)
- `IP_STATUS_TRANSITION_INVALID` (409)
- `IP_ADDRESS_RETIRED` (409)
- `IP_POOL_UNCHANGED` (409)

Reused: `SEND_ACCOUNT_NOT_FOUND`, `CONFIGURATION_ERROR`, `VALIDATION_FAILED`, `FORBIDDEN`, `UNAUTHORIZED`.

### 11.2 Jobs
| Job | Queue | Trigger | Behaviour |
|---|---|---|---|
| `send-ip-warmup` | maintenance | `5 0 * * *` | D10. Logs `{ stepped, activated, skippedAlreadyRan }`. A malformed schedule fails closed with an error log plus alert, and nothing is changed. |
| `send-blocklist-check` | maintenance | `35 * * * *` (D4) | Redis lease. IPs (non-retired) first, then domains (keyset pages of 200). DNS concurrency is bounded (10) within a wall budget (20 min). Answers are interpreted per D5. Inconclusive results write no row and raise a deduplicated alert. |
| `send-ip-sync` | provisioning | outbox `send.ip_address_changed` | D15 |
| `deliver-email` (changed) | send-delivery | existing | Step 3c IP choice. D9 wait. `sourceIp` on submit. |

### 11.3 Logging and alerts
- pino events: `send_ip_selected` (ids only), `send_ip_capacity_wait`, `send_ip_pool_exhausted`, `send_ip_warmup_step`, `send_blocklist_listed`, `send_blocklist_delisted`, `send_dnsbl_inconclusive`.
- `alertSink.sendAlert` fires for `send_ip_blocklisted`/`send_domain_blocklisted` (critical), `send_ip_pool_exhausted` (warning, deduped hourly via Redis `SET NX EX 3600`), and `send_dnsbl_misconfigured`.
- No message bodies or recipients are logged.

---

## 12. Automated Testing Strategy (mocked Prisma and Redis; Jest)

The task-mandated tests are marked ★.

**DNS and MailServer adapters:**
- T-A1: `FixtureDnsResolver.resolveA` with found, not_found, per-resolver disagreement, and errors.
- T-A2: the public resolver's `resolveA` maps ENOTFOUND/ENODATA to `not_found` (mocked `Resolver`).
- T-A3: `FakeMailServer.ensureSendingIp` is idempotent and records `sourceIp`.

**Pool and IP service (`ip-pool.service.test.ts`):**
- ★ T-P1: a new IP is `warming`, `warmupDay = 0`, `dailyCap = schedule[0]`, audited, with an outbox event.
- T-P2: duplicate address → 409.
- ★ T-P3: a dedicated pool for a non-enterprise account → `DEDICATED_IP_REQUIRES_ENTERPRISE`; enterprise → created and audited.
- T-P4: a second dedicated pool → 409.
- T-P5: `kind ≠ dedicated` → 422.
- T-P6: D11 transitions (pause, resume to warming vs active, retire is terminal, moving a retired IP → 409).
- T-P7: a malformed schedule → `CONFIGURATION_ERROR`.

**Warm-up (`warmup.service.test.ts`):**
- T-W1: one step updates `daily_cap`.
- ★ T-W2: running twice on the same day gives exactly one step (marker `affectedRows = 0` on the second run).
- T-W3: the last step → `active`.
- T-W4: blocklisted and paused IPs are not stepped.
- T-W5: a schedule shorter than `warmup_day` → `active`.

**Selection and worker (`ip-selection.service.test.ts`, `send.jobs.test.ts`):**
- ★ T-D1: a trial account's message gets a `send_trial` IP. `ip_id` is written fenced, and `submit` receives `sourceIp`.
- ★ T-D2: an account with a dedicated pool uses only that pool, even when the shared pools have room. If the dedicated pool is full, it waits.
- ★ T-D3: cap 2 and three messages → the third is delayed via `moveToDelayed`, with no attempt consumed, the claim released to `queued`, and no submit.
- ★ T-D4: a blocklisted IP is never picked, even if it has room.
- T-D5: the starter and enterprise mapping comes from `send.tier_ip_pools` (D1); a missing setting → retryable `CONFIGURATION_ERROR`.
- T-D6: no eligible IP → delayed by `send.ip_capacity_retry_seconds`, with an alert.
- T-D7: the capacity script's logic is unit-tested with an in-memory Redis stub. It covers concurrency simulation (20 parallel picks against cap 5 → exactly 5 succeed) and refund on `permanent_rejected` and `transient_not_accepted`, but **not** on `outcome_unknown`.
- T-D8: ownership lost at the `ip_id` write → refund, no submit.

**Blocklist (`blocklist.service.test.ts`):**
- T-B1: IPv4 and IPv6 query names.
- T-B2: answer interpretation (`127.0.0.2` listed, `127.255.255.254` inconclusive, NXDOMAIN clean, all-error inconclusive, DBL `127.0.1.255` error).
- ★ T-B3: the fixture lists an IP → `blocklisted = true`, one row per list, and **one** alert email per active deliverability or super_admin staff member (disabled and other roles excluded).
- ★ T-B4: the next fully clean check → `blocklisted = false`, with no new alert.
- T-B5: listed on two lists, one clears → stays `true`.
- T-B6: an inconclusive list writes no row and does not change the flag.
- T-B7: a listed domain → alert; only sendable send or both domains are checked; retired IPs are skipped.
- T-B8: overlapping runs → the dedupe key gives a single email per staff member.
- T-B9: DNS is called while no transaction is open (assert ordering with mocked `$transaction`).

**Routes (`ip-pool.routes.test.ts`, supertest):**
- T-R1…T-R5: happy paths and response shapes for all 5 routes.
- T-R6: `.strict()` unknown field → 422.
- T-R7: invalid or private IP → 422.
- T-R8: `ar`/`en` messages.
- ★ T-R9: customer token → 403 on **every** route.
- ★ T-R10: `support`, `finance`, `sales` → 403 on every route.
- T-R11: no token → 401.
- T-R12: `deliverability` and `super_admin` → allowed.

**Other:**
- `tenant-scope.test`: the new models are global.
- `permissions.test`: unchanged.
- Seed tests: `platform.seed.test.ts` and the catalog seed test assert the new settings, templates, and that `dedicated_ip` is inactive.
- **Real DB/Redis checks (Pre-PR gate only, gated):** migration apply; CHECKs (`dedicated` without tenant rejected, shared with tenant rejected, XOR both/neither rejected, `daily_cap = 0` rejected); RESTRICT FKs; seeded pools present; Lua cap under real Redis concurrency; the `send-integration` suites with a seeded IP.

---

## 13. Documentation Deliverables (Stage 2)
- `AGENT/features/send-ip-pools/IMPLEMENTATION_REPORT.md`, including the four mandatory history sections.
- `AGENT/PR/send-ip-pools.md` (10-section template).
- `AGENT/api/testing/send-ip-pools-api.md`, plus an update to `api-inventory.md`.
- `docs/postman/Mail-Real all team.postman.json`: a new "Admin · Send IP pools" folder with the 5 requests, using existing variables. JSON validated.
- `AGENT/project-context/`: BACKGROUND_JOBS_AND_EVENTS (3 jobs and 2 events), MODULE_DEPENDENCIES (new boundaries), DATABASE_ARCHITECTURE (3 tables), EXTERNAL_INTEGRATIONS (`resolveA`, `ensureSendingIp`, `sourceIp`, DNSBL resolver), CONFIGURATION_REFERENCE (6 settings), KNOWN_LIMITATIONS_AND_RISKS (§15), NOTIFICATIONS (2 templates).
- `prisma/README.md` (§5.3).

---

## 14. Implementation Order
1. Integrations: `resolveA` (interface, public, fixture, tests), then `ensureSendingIp` and `sourceIp` (interface, fake, proxy, tests).
2. Schema: Prisma models, migration SQL, `prisma/README.md`, `tenant-scope.ts`. Run `npx prisma validate` (offline).
3. Errors (codes and messages), events, constants.
4. Public boundary additions: `findActiveStaffByRoles` and `listSendableSendDomainsForBlocklist`.
5. Repository → service → schemas → controller → routes (staff CRUD), then mount in `api.ts`, then tests.
6. Capacity Lua and the selection service, then the `send.jobs.ts` step 3c and the `assignIpToClaimedMessage` repository method, then the worker token, then tests.
7. Warm-up service and job, schedule, worker dispatch, tests.
8. Blocklist service and job, listeners (alert, sync), `send-ip-sync` job, tests.
9. Seeds (platform settings and templates, catalog add-on) and seed tests. Then the integration helper IP fixture.
10. Offline checks: `npx prisma validate`, lint, typecheck, `check:circular` (0), `test:unit`, `test:integration` (mocked).
11. Docs, Postman, PR description, report. Final diff review. **Stop. No commit.**

**Deploy-order note for the PR:**
1. `prisma migrate deploy`
2. `prisma generate`
3. Seed the new settings, templates, and add-on
4. **Staff add at least one IP to each mapped pool**
5. Deploy the API and worker. Until step 4 is done, Send messages wait in `queued` (F-12).
6. Configure the DNSBL resolver and licensing (D5).

---

## 15. Known Limitations and Residual Risks
- **Real MTA:** sending-IP binding, `ensureSendingIp`, and `sourceIp` are verified only against `FakeMailServer` (`[REAL-MS]`).
- **DNSBL in production** needs a non-public resolver plus licensing (D5). Until then, results are inconclusive: alerts fire, but no false "listed" or "clean" is ever recorded.
- **Redis-only IP counters (F-18):** a Redis flush or failover without persistence resets that day's counts and could let an IP exceed its warm-up cap for the rest of that day. Mitigation: Redis persistence (AOF), as already assumed by the Send quota and BullMQ.
- **TOCTOU on pause:** a message whose IP was chosen just before a staff pause may still go out on that IP. This affects a single in-flight message and does not violate the cap.
- **`blocklist_checks` growth:** roughly (IPs × 2 + sendable domains × 1) × 24 rows per day. For example, 20 IPs and 1,000 domains give about 25k rows per day, or about 9M per year. A retention follow-up is proposed (D12).
- **Notification templates:** if `send.ip_blocklisted` or `send.domain_blocklisted` is not seeded, `notify()` cannot render. The `alertSink` critical log still fires.
- **Waiting messages:** messages that wait more than 31 days would fall outside the reconciler's partition window. This is unrealistic given the D9 delays and is documented only.

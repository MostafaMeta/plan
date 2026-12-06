# Send IP Pools, Warm-up & Blocklist Monitoring — Implementation Plan

**Feature folder:** `AGENT/features/send-ip-pools/`
**Target modules:** `src/modules/send/ip-pools/` (fill the empty stubs) + `src/integrations/dns/` (A-record lookup) + `src/integrations/mail-server/` (sending-IP registration + source IP on submit) + `src/modules/send/send.jobs.ts` (IP choice, warm-up job, blocklist job) + `/admin/v1/send` staff routes
**Stage:** Stage 1 — plan only. No code, schema, migration, seed, Postman, database, Redis, or Git branch change has been made.
**Revision:** Rev. 5 (2026-12-06). This is a narrowly scoped review correction of Rev. 4. It finishes N3 consistency (§10.4, T-Q4), defines the O-1 claim and transaction sequence and its reset semantics, and documents the `send_message_alerts` retention and orphan guarantees. No confirmed decision changed. Previous revision: Rev. 4 (2026-12-06). O-1…O-4 are **RESOLVED** by the user (§3.3a). Fixes five review findings (N3 dedupe consistency, N1 tests, N4 scope, N5 owner channels and fallback, N5 future-scheduled messages). Adds a durable alert-ledger design (§3.4-N3, §3.4-O1). Rev. 3 incorporated N1–N6, and Rev. 2 incorporated D1–D17.

### Revision History
| Rev | Date | Summary |
|---|---|---|
| Rev. 1 | 2026-12-02 | First Stage 1 plan, with proposed decisions D1–D17. |
| Rev. 5 | 2026-12-06 | **Review-correction only (no decision changed):**<br>(1) **F1 completed:** §10.4 no longer sends a daily Redis-deduplicated count alert. The scan emits only the durable per-message N3 alert (§3.4-N3), and the run's count is a log metric only. T-Q4 is rewritten.<br>(2) **O-1 sequence:** the alert decision, the ledger write, the outbox event and the fenced release to `queued` happen in **one transaction while the claim is still owned**. `moveToDelayed` runs only after commit. The incorrect "claim is held" wording for after the release is removed (§3.4-O1, §10).<br>(3) **O-1 reset:** logical end at a terminal status is immediate, while physical deletion of the row happens at retention. A successful reservation deterministically deletes the `capacity_never_fit` row in the same transaction as the fenced `ip_id` assignment. The Rev. 4 job-data flag is removed.<br>(4) **`send_message_alerts` guarantees:** why there is no FK, the exact retention transaction, why no deletion path leaves orphans, insert-vs-retention serialization through a `FOR SHARE` existence check, and the independence of the two alert types (§3.4-L, §7.4).<br>Sections changed: header, §1 AC-12, §3.4-N3, §3.4-O1, new §3.4-L, §5, §7.4, §10, §10.4, §11, §12, §15. |
| Rev. 4 | 2026-12-06 | **O-1…O-4 resolved by the user:**<br>• **O-1:** never-fit stays `queued` with a critical alert that recurs at most every 24 h per message.<br>• **O-2:** any move to or from a dedicated pool needs `ip_pools.transfer_dedicated` (`super_admin` only).<br>• **O-3:** soft delete, meaning terminal `cancelled`, payload deleted, job removed, row kept.<br>• **O-4:** the 24 h expiry includes future-scheduled messages.<br>**Review findings fixed:**<br>• **F1:** N3 dedupe is now one rule everywhere: one alert per message per continuous condition, recorded in a durable `send_message_alerts` ledger committed with an outbox event in the same transaction. The Redis-only marker and the daily-dedupe wording are removed.<br>• **F2:** the obsolete "permanent misfit → failed" expectations are removed, and N1 and O-1 tests added.<br>• **F3:** N4 four-case authorization matrix, with route-level and service-level checks.<br>• **F4:** owner notification grounded in code: active owner only, in-app plus one external channel (email, or SMS only when no email), durable per-channel dedupe keys, no exactly-once claim.<br>• **F5:** future-scheduled messages are explicit in the sweep, worker, cleanup and tests.<br>Sections changed: header, §1, §3.2 (D3, D9, D11, D14), §3.3, §3.3a, §3.4, §5, §7.4, §8, §10, §11, §12, §15, §16. |
| Rev. 3 | 2026-12-06 | **N1–N6 confirmed by the user** (§3.3), with design detail in §3.4:<br>• **N1:** wait-until-capacity; the Rev. 2 "permanent misfit → failed" branch is removed; the never-fit case stays **open (O-1)**; schedule validation tightened (non-decreasing, last ≥ 150); waits are aware of the warm-up step.<br>• **N2:** cross-IP over-count accepted.<br>• **N3:** 24 h threshold, per-message dedupe.<br>• **N4:** `super_admin`-only transfers via the new permission `ip_pools.transfer_dedicated` (scope **O-2**).<br>• **N5:** `domains.send_blocklisted_at`; blocked-domain messages wait hourly and are `cancelled` after 24 h (meaning **O-3**, scope **O-4**); Workspace unchanged (verified); `SEND_DOMAIN_BLOCKLISTED`, `sendBlocklisted`, transition-only owner notification.<br>• **N6:** `configuration_version` / `confirmed_configuration_version`, using the existing versioned MailServer compare-and-set contract (`setSendingIp` / `getSendingIp` replace `ensureSendingIp`); new `send-ip-sync-reconcile`.<br>Also updated: §1, §5, §7, §8, §10, §11, §12, §14, §15, §16. |
| Rev. 2 | 2026-12-06 | Recorded the user's rulings on D1–D17 (§3.2). **D13 rejected:** the parallel-coordination content is removed. **D14 changed:** a listed domain is now **blocked from sending**, not only alerted (§3.2, §7.4, §10). D3 now covers the per-message reservation ledger, retry/crash accounting and the impossible-to-fit analysis (no splitting). D5 now uses strict multi-resolver aggregation with per-provider response codes. D9 adds long-queued monitoring, delayed-job recovery and a durable scan beyond the 31-day window (§10.4). D11 adds a cross-tenant transfer policy (question N4). D15 adds an MTA-readiness gate (question N6). D17: system-actor audit verified in code. New findings F-19…F-25. Tests (§12), risks (§15) and the operational section (§16) updated. |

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
8. Periodic DNSBL job on `maintenance`.
   - It records `blocklist_checks` rows, flips `ip_addresses.blocklisted`, and alerts active `deliverability` and `super_admin` staff by email through `notify()`.
   - **D14:** a listed domain is blocked from Send through a dedicated domain flag. Sendability checks enforce the flag. It is cleared only when every provider is conclusively clean.
8a. **D9:** monitoring of messages that stay queued too long, plus a durable scan that recovers `queued` and expired `sending` messages older than the reconciler's 31-day window (§10.4).
8b. **D15/N6:** MTA-readiness gate. An IP becomes selectable only after the MailServer confirms its current `configuration_version` (§3.4-N6).
8c. **N5 (Rev. 3):**
   - Messages of a blocked domain wait and are rechecked hourly. After 24 h of continuous block, **every** queued message of the domain becomes `cancelled`, including future-scheduled ones (O-3 and O-4 resolved).
   - The owner is notified on the block transition.
   - `SEND_DOMAIN_BLOCKLISTED` and `sendBlocklisted` are added.
9. Catalog seed: `dedicated_ip` add-on with the provisional-price pattern (Q-01).
10. Platform-settings seed: warm-up schedule, blocklist zones, tier→pool map, DNSBL resolvers, and wait delay.

### 1.3 Out of scope / deferred
- The messaging-app channel of FR-ADM-04 (D6).
- Self-service purchase of `dedicated_ip` and billing wiring (D7).
- Staff manual delisting, editing `daily_cap`, and deleting pools or IPs. (Rev. 2: blocking a listed domain is now **in scope**, per D14.)
- Splitting one message across several IPs or recipient batches (D3: not compatible with the message model, F-23).
- New messaging-app integrations (D6).
- Configuring the real MTA. `MAIL_SERVER_PROVIDER=real` is still not implemented in the repo.
- Retention of `blocklist_checks` (D12).

### 1.4 Acceptance criteria
| # | Criterion | Proven by |
|---|---|---|
| AC-1 | A Send message is submitted only with an IP from the correct pool: the account's dedicated pool if one exists, else the tier-mapped shared pool. The IP id is stored in `send_messages.ip_id` and passed to `MailServer.submit`. | unit tests T-D1…T-D6 |
| AC-2 | No IP ever exceeds its daily cap. Counting is an atomic Redis `INCRBY` then check (with rollback) in one Lua script. With no room, the job is delayed and nothing is sent. | T-D3, T-D7; real-Redis concurrency test in the Pre-PR gate |
| AC-3 | A new IP is `warming`, has `warmup_day = 0`, and `daily_cap = schedule[0]`. The daily job advances each non-blocklisted warming IP by exactly one step per UTC day, and makes it `active` after the last step. | T-W1…T-W5 |
| AC-4 | A scheduled check finds a newly listed IP or domain. The IP gets `blocklisted = true` and the worker stops picking it. The domain is blocked from Send. Each active `deliverability` or `super_admin` staff member gets one email per new listing. Both flags clear only after a check where every required provider and resolver is conclusively clean. **Detection is hourly (D4), not immediate.** The alert is sent promptly after detection. | T-B1…T-B14 |
| AC-7 | No message waiting for IP capacity is lost or silently orphaned. Delayed jobs survive restarts and Redis loss, messages older than 31 days are still recovered, and long waits trigger alerts. | T-Q1…T-Q6 |
| AC-8 | One message never consumes an IP's daily cap twice on the same UTC day because of retries, re-claims, delayed jobs or crashes. Reservations are atomic. The only exception is the confirmed N2 cross-IP over-count after an unknown outcome. | T-D9…T-D12, T-N2a/b |
| AC-9 (Rev. 3/4) | A blocked domain's queued messages, **due or future-scheduled (O-4)**, are never submitted. After 24 h of continuous block they are `cancelled` (O-3), with the payload deleted and the job removed, and no concurrent worker can submit them. After a clear, they become eligible only through the normal checks. | T-N5a…T-N5h |
| AC-10 (Rev. 3) | The owner gets exactly one notification per block transition, never one per hourly observation. | T-N5i, T-N5j |
| AC-12 (Rev. 4) | Every N3 long-queued message produces exactly one **durable alert record** for its continuous condition, even across Redis loss and crashes. A never-fit message (O-1) stays `queued`, and its critical alert recurs at most once per 24 h while the condition lasts. External delivery is at-least-once, not exactly-once. Ledger rows never outlive their message's retention (§3.4-L). | T-N3a…T-N3h, T-Q4, T-O1a…T-O1j, T-L1…T-L5 |
| AC-11 (Rev. 3) | An IP is selectable only when the MailServer has confirmed its current configuration version. Stale or out-of-order confirmations never mark it ready. | T-N6a…T-N6f |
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
- **Code (Rev. 1 reviewed `origin/main` = `b6454d3`; Rev. 2 re-checked against the local `origin/main` ref = `721d758`, last fetched by the user and not re-fetched in Stage 1, see F-26):**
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
  - **Rev. 2 additions:**
    - `domains/dns-checks/dns-check.service.ts` (status rewrites)
    - `mail/mail.jobs.ts` (`setDomainSending` derivation)
    - `email.repository.ts` `findQueuedMessagesForReconcile` / `findExpiredSendingMessagesForReconcile` (31-day bound) and `findMessageStatusesByIds` (no time bound)
    - `send.jobs.ts` `cleanupOrphanSendPayloads`
    - `events/event.repository.ts:544` (retention excludes `queued`/`sending`)
    - migration `20261130120000` (partitions `p2026_11`..`p2027_12` + `p_max`)
    - `identity/audit/audit.repository.ts:196-240` and migration `20261111120000_audit_log_allow_system_actor`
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
| F-9 | `MailServer` has no IP registration method, and `SubmitMessageInput` has no source-IP field. | Add `setSendingIp(...)` and `SubmitMessageInput.sourceIp?`. Implement both in `FakeMailServer` and the `mailServer` proxy. |
| F-10 | `createEmailInTx` requires `tenantId` and `userId`. Staff are not `users`, and `StaffUser` has no locale. `notify()` accepts an explicit `to` with no `userId`. | Staff alerts go through `notify()` (as the task says) from a **critical outbox listener**. This gives at-least-once delivery plus a dedupe key, so there is exactly one email per staff member. Locale per D16. |
| F-11 | The catalog seed upserts add-ons with `priceMonthlyPiasters: 0n` and the default `isActive = true`. Add-on checkout accepts any active add-on of the same product. With no eligibility entry, the add-on is unrestricted. | A seeded **active** `dedicated_ip` at 0 EGP could be bought by any active Send subscriber. Recommended: seed it `isActive: false` (D7). This needs an optional `isActive` field on `AddonSeed`. |
| F-12 | Once IP choice is mandatory, **all Send delivery waits until at least one usable IP exists in the mapped pool.** The same applies to dev, fake, and the real-DB `tests/integration/send/**` suites. | Deploy runbook ordering (§14, §10 of the PR). Update the `tests/setup/send-integration-helpers.ts` fixtures to seed an IP. Decision D9 covers the alerting. |
| F-13 | (Rev. 2: the coordination concern was rejected by the user, D13.) The implementation follows the normal workflow from a freshly fetched `origin/main`, on the branch the user names. | No coordination workflow. No other feature's work is touched or merged. |
| F-14 | `send_messages.ip_id` already exists, and `send-emails` inserts `ip_id = NULL`. No schema change is needed there. | The worker writes it with a claim-fenced `UPDATE`. |
| F-15 | Schema Lessons type `inet` has no MySQL or Prisma equivalent. | `VARCHAR(45)` holds the canonical text form. Validation and normalization use `node:net` (`isIP`). IPv6 is canonicalized to compressed lowercase. DNSBL query names use reversed octets (IPv4) or reversed nibbles (IPv6). |
| F-16 | `ip_addresses` has no `created_at` or step timestamp. "Safe to run twice on the same day" therefore needs a per-day marker that does not change the table (D10). | `system_locks` row `send_ip_warmup:<YYYY-MM-DD>`, inserted in the same transaction as the step. |
| F-17 | On main, no API moves an account to the `enterprise` tier. Tier changes belong to the pending deliverability plan. | The enterprise check reads `send_accounts.tier` under `FOR SHARE` and works with any future tier-change path. |
| F-18 | Redis-only IP counters (as the guide specifies) have no DB floor, unlike the Send quota. Losing Redis data (flush or failover without AOF) resets that day's counts. | Documented as a residual risk (§15). No extra table is proposed, to stay "exactly as schema". |
| F-19 | **The domain status model cannot represent a blocklist block safely (D14).** `domains.status` (`pending`, `verifying`, `verified`, `degraded`, `failed`) is rewritten on every DNS verification run by `dns-check.service.ts` (lines 401–511 set `failed`, `degraded` or `verified`). `mail.jobs.ts` (around line 500) also derives MTA `setDomainSending` from it. A blocklist block stored there would be overwritten within minutes by the DNS loop, and restoring it would overwrite real verification failures. That violates D14 rules 4 and 6. | A **separate** block marker is needed, which means a schema change: one nullable column, §7.4. It must be enforced in the single sendability function `evaluateSendable` (`domains.public.ts`), which both the API (`findDomainByNameForTenant` → `email.service`) and the worker (`isDomainSendableForTenant`) use. No new status values. |
| F-20 | **31-day blind spot:** `findQueuedMessagesForReconcile` (Pass 1) and `findExpiredSendingMessagesForReconcile` (Pass 2) both filter `created_at >= NOW() - 31 DAY`. A message older than that whose BullMQ job is lost (Redis loss) is never re-enqueued. A message whose `sending` claim expires after 31 days is never recovered. Partitions run `p2026_11`..`p2027_12` plus a `p_max` catch-all, and there is no partition-drop job. Log retention excludes `queued`/`sending` (`event.repository.ts:544`). Payload cleanup keeps payloads of non-terminal messages and looks status up by id with no time window. So **only the two reconciler passes** have the gap. | §10.4: an hourly durable scan with no lower time bound over `status IN ('queued','sending')`, using the existing `(status, created_at, id)` index. It reuses the Pass 1 and Pass 2 per-row handlers. This makes an unbounded wait safe. |
| F-21 | **Audit system actor verified in code.** `audit.repository.ts:207-223` requires zero actor ids when `ctx.actor.kind === "system"` and throws otherwise. The DB CHECK `audit_log_at_most_one_actor_chk` (migration `20261111120000`) allows that. `tenantId` comes from `input.tenantId ?? ctx.actor.tenantId`. Existing jobs build `{ requestId: "system", locale, actor: { kind: "system", tenantId? } }` (`billing.jobs.ts:44`, `mail.deletion.jobs.ts:74`). | Blocklist and delist audits use `actor.kind = "system"`, not just `tenantId: null`. IP rows use `tenantId: null`, or the dedicated pool's tenant. Domain rows use `tenantId: domain.tenantId`, which also makes them visible in that customer's `GET /api/v1/audit`. |
| F-22 | A blocked domain fails `evaluateSendable`. If the blocklist job only selected "sendable" domains, a blocked domain would drop out of the checks and **never be cleared**. | The domain lister selects domains that are sendable **when the blocklist flag is ignored**, and also every currently blocked domain (§5.3). |
| F-23 | **Splitting a message is not compatible with the current model (D3):** one `send_messages` row per message with a single `status` and a single `ip_id`; one `MailServer.submit` per message, deduplicated by `messageId`; a message-level `sent` event with a unique dedupe key; quota units committed when the request is accepted. | No splitting. Impossible-to-fit messages are handled per §3.2 D3 and question N1. |
| F-24 | No per-recipient delivery state exists before submit. Recipient-level rows appear only in `send_events` after MTA results. | Cap accounting is done as a **per-message reservation** of `n` unique recipients. That is the smallest unit the model can claim atomically, and it is consistent with the message claim. |
| F-25 | `MAIL_SERVER_PROVIDER=real` is not implemented. Nothing in the repo can show that a real MTA supports registering and binding a source IP. | Production prerequisite (D15). The selection gate depends on a DB readiness marker, not on adapter behaviour (question N6). |
| F-26 | **Baseline moved between Rev. 1 and Rev. 2.** Local `origin/main` is now `721d758` (PR #68, templates and suppressions, merged). Between `b6454d3` and `721d758`, the only changes to files this plan cites are `send.prisma` (templates models), `tenant-scope.ts` (+2 global models) and `email.repository.ts` (`template_version_id` added to the insert). None affects IP selection, the reconcile windows, domains, DNS or MailServer. `ip-pools/*` is still empty on `721d758`, and `resolveA` is still absent. The working tree is currently on `feat/send-deliverability` (`95d84ee`, not on `origin/main`) with uncommitted user changes (`.gitignore`, the Postman collection, `email.repository.ts`). This plan does not touch them. | Rev. 2 is valid against `721d758`. The approved branch will be cut from a freshly fetched `origin/main` per the workflow, and the baseline will be re-verified then. The migration timestamp stays after `20261202140000`. |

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
  - **Rev. 2 (user, D14):** a listed domain is also **blocked from sending** until every provider is conclusively clean.
- Only an enterprise account can get a dedicated pool. Any other tier is refused.
- `dedicated_ip` add-on with the provisional-price pattern.
- `GET /admin/v1/send/ip-addresses` with `pool` and `status` filters returns address, pool, status, warmup_day, daily_cap, today's count, and the last blocklist result.

### 3.2 Decision log: final status and implementation impact (user rulings 2026-12-06)

Status key:
- **Approved:** confirmed by the user as proposed.
- **Approved+:** approved, with extra user requirements.
- **Changed:** the user replaced the proposal.
- **Rejected:** the user rejected the proposal.
- **Pending:** a sub-question still needs an answer (see §3.3).

---

**D1 — Tier-to-pool mapping. Approved.**

| Tier | Pool |
|---|---|
| trial | `send_trial` |
| starter | `send_trial` |
| trusted | `send_trusted` |
| enterprise, no dedicated pool | `send_trusted` |
| enterprise, with a dedicated pool | its own dedicated pool |

- **Mandatory isolation rule:** if a tenant has a dedicated pool, the worker uses **only** that pool. It never falls back to a shared pool, whether the dedicated IPs are full, paused, retired, blocklisted or not ready. The message follows the D9 capacity-wait behaviour instead.
- The dedicated-pool check runs **before** the tier is read, keyed by `message.tenantId`. This holds for any tier: a tenant that keeps a dedicated pool after leaving enterprise still uses only that pool.
- Impact:
  - The setting `send.tier_ip_pools` holds the four tier→shared-kind entries. It is validated, and a missing or malformed value fails closed.
  - `ip-selection.service.ts` resolves the dedicated pool first.
  - Tests T-D1, T-D2, and T-D2b (no fallback even when shared pools have room and every dedicated IP is paused, blocklisted or not ready).

---

**D2 — Warm-up schedule. Approved, provisional.**
- The 30-step schedule `[50 … 100000]` is seeded with `TODO(ops)` both in the seed code and in the setting `description`: *"PROVISIONAL — pending Operations review and approval (BRD §21/§22); not the final production policy."*
- Added validation, from D3 and **tightened in Rev. 3 (N1, O-1)**: the schedule must be a non-empty, **non-decreasing** array of positive integers (FR-DLV-08 "rising"), and its **last value must be at least `SEND_MAX_UNIQUE_RECIPIENTS_PER_MESSAGE` (150 = 3 × 50)**. Otherwise `CONFIGURATION_ERROR`, the warm-up job does nothing, and the worker fails closed. This keeps every message fit-able eventually (see D3).
- The PR deployment checklist lists "Operations sign-off of `send.warmup_schedule`".

---

**D3 — Daily cap accounting. Approved+ (Option B: per unique envelope recipient).**

*Unit.* `n` = the count of unique normalized `to ∪ cc ∪ bcc`, computed exactly as the worker's existing `allRecipients` set (`send.jobs.ts:417`).

*Reservation model.* This is the smallest atomic unit the model can claim (F-24).
- Redis keys, all hash-tagged by UTC day `{d}`:
  - `send:ip:{d}:cnt:<ipId>`: the counter.
  - `send:ip:{d}:res:<messageId>`: the message's reservation, a small hash `{ ipId, n, submitted }` with a 48 h TTL.
- **One Lua script** `reserve` (atomic) does the following:
  1. If a reservation exists for this message and day, **and** its IP is still among the eligible candidates the caller passed in, return that IP **without incrementing**. A retry, re-claim, delayed-job replay or post-crash run on the same day never counts twice.
  2. If a reservation exists but its IP is no longer eligible (paused, blocklisted, retired, moved, not ready, or full for a new `n`):
     - If `submitted = 0` (never handed to the MTA): **refund** it (`DECRBY n`, floored at 0) and continue to step 3, in the same script.
     - If `submitted = 1`: the previous submission's outcome is unknown. Keep it counted on the old IP and continue to step 3. See question **N2**: this is the only case where one message can count on two IPs.
  3. Pick the eligible IP with the lowest `count/cap` where `count + n ≤ cap`. Run `INCRBY n` and `HSET res {ipId, n, submitted:0}`, then return it. If none fits, return a reason: `FULL` (an eligible IP exists but has no room) or `NONE` (no eligible IP).
- The script `markSubmitted` sets `submitted = 1` just before `MailServer.submit`.
- The script `refund` (`DECRBY` floored at 0, plus `DEL res`) runs only when the outcome is definitely "not accepted": `permanent_rejected`, `MailServerValidationError`, `transient_not_accepted`, ownership lost before submit, or a pre-submit abort.

*How reservations stay consistent with the message claim.*
- Reserve, mark-submitted and refund are called only by the worker that holds the claim.
- `ip_id` is written with a claim-fenced `UPDATE … JOIN ip_addresses`, which re-checks that the IP is still in the expected pool and still eligible (§10.1).
- If the fenced write affects 0 rows: refund (when not yet submitted) and stop.

*Unused or abandoned reservations.*
- A crash after reserving and before submit leaves `submitted = 0`. A same-day retry reuses it (step 1). If the message is never retried that day, the units stay counted until the key expires at the day boundary. This is a conservative under-use, never an overrun.
- Reconcile Pass 2 (`not_found` → release to queued) leaves the reservation in place, and the next attempt reuses it.
- Retries on a new UTC day reserve against that day's counter. They may resubmit, which the MTA deduplicates by `messageId`, so the new day's count reflects a real attempt.

*Impossible-to-fit (a message with n = 150 when the largest available cap is 100).* I examined the model (F-23):
- **Splitting is not safe:** single row, status and `ip_id`; single MTA submit deduplicated by `messageId`; one `sent` event per message. It would need sub-message identities, which is out of scope and would be a product change.
- **Rev. 3: N1 is confirmed as "wait until capacity is enough" (§3.3, §3.4-N1). Items 1–2 below stand. Item 3 is rewritten in Rev. 4: the never-fit case is resolved by O-1 (stays `queued`, controlled critical alert).**
  1. **Prevented by configuration:** D2 validation guarantees `max(schedule) ≥ 150`, so any warming IP eventually reaches a cap that fits any message.
  2. **Temporary misfit:** `n` exceeds every eligible IP's **current** cap, but some eligible warming IP will reach `n` as warm-up continues. The message waits (D9, delay to the next UTC midnight) and is covered by long-queued monitoring. Example: a fresh dedicated pool on day 0 (cap 50) delays a 150-recipient message to day 2 (cap 150).
  3. **Never-fit** (the invariant is broken; O-1 resolved in Rev. 4): `n` > the pool's attainable ceiling, where the ceiling is the largest **active** IP `daily_cap` and, when any IP is `warming`, `max(schedule)`.
     - The message **stays `queued`**, is re-evaluated every `send.ip_capacity_retry_seconds`, and raises a critical alert under the controlled recurrence policy in §3.4-O1.
     - It **never** becomes `failed` or `cancelled` automatically.
     - Paused or blocklisted-only pools are treated as "no usable IP" and wait, because those states are reversible.

*Tests:* T-D9 (retry on the same day does not double count), T-D10 (delayed-job replay and re-claim after a crash reuse the reservation), T-D11 (concurrent workers: 20 messages against cap 5 → exactly 5 reserve), T-D12 (switching a not-submitted reservation refunds the old IP), T-D13 (Rev. 4: never-fit → stays `queued`, critical alert, no state change; see T-O1a…f), T-D14 (temporary misfit → waits).

---

**D4 — Blocklist interval. Approved: hourly at minute 35.**
- **Explicit operational limitation:**
  - **Detection** of a new listing can lag the real listing by up to about 1 hour, plus the run's duration.
  - The **alert** is sent promptly **after detection**: an outbox event at commit, relayed by the worker, then `notify()`.
  - The plan and PR never claim immediate detection. "Instant alert" (FR-ADM-04) is met relative to detection only.

---

**D5 — DNSBL resolver and interpretation. Approved+.**
- **Resolvers:**
  - A separate setting `send.dnsbl_resolvers` drives a dedicated `PublicDnsResolver` instance.
  - The `dns.public_resolvers` path used by domain verification is untouched.
  - Every configured DNSBL resolver is **required**.
  - An empty list with `DNS_RESOLVER=public` means the job skips the run and sends the alert `send_dnsbl_misconfigured`.
- **Provider configuration, never one generic rule.** The settings `send.dnsbl_ip_providers` and `send.dnsbl_domain_providers` replace the plain zone lists. Each entry looks like `{ zone, listedCodes: [ "127.0.0.2", … ] | ranges, errorCodes: [...] }`.
  - Seeded values, **to be re-verified against each provider's current documentation during Stage 2 and cited in the report:**

    | Provider | Listed | Error / not a listing |
    |---|---|---|
    | `zen.spamhaus.org` | `127.0.0.2`–`127.0.0.11` | `127.255.255.252`, `.254`, `.255` |
    | `b.barracudacentral.org` | `127.0.0.2` | — |
    | `dbl.spamhaus.org` | `127.0.1.2`–`127.0.1.106` | `127.0.1.255` and `127.255.255.x` |

  - Any **unknown** code is treated as an error.
- **Per-resolver result:**
  - **listed**: every returned A value is a listed code.
  - **clean**: `not_found` (NXDOMAIN or NODATA).
  - **error**: timeout, resolver error, an error code, an unknown code, or a mix of listed and unknown codes.
- **Aggregation per target and provider:**
  1. Any resolver **listed** → **listed** (rule 1).
  2. **Clean** only when **every** required resolver is clean (rule 2).
  3. Anything else is **inconclusive**: NXDOMAIN plus a timeout (rule 3), any error, error code or conflict (rule 4).
- **Persistence:**
  - Listed → `listed = true` row. Clean → `listed = false` row. Inconclusive → **no row**, no state change, never clears (rule 5), and a log entry plus an hourly deduplicated alert.
  - No misleading `listed = false` history is ever written for an inconclusive result.
- **Production prerequisites** (PR §10, §16 here):
  - Non-public recursive resolver(s).
  - Spamhaus DQS or another commercial-use agreement.
  - Barracuda BRBL registration.
  - Re-verified response-code tables.

---

**D6 — Messaging-app alerts. Approved: deferred.**
- Email via `notify()` plus `alertSink.sendAlert` only.
- No new integration.

---

**D7 — `dedicated_ip` add-on. Approved.**
- Internal catalog placeholder:
  - `product: send`, `unit: per_unit`, `priceMonthlyPiasters: 0n` with `TODO(Q-01)`, **`isActive: false`**.
  - Not purchasable, because checkout rejects inactive add-ons (`payment.service.ts:436`, `ADDON_NOT_AVAILABLE`).
  - The seed test asserts it is inactive.
- No billing listener.
- Provisioning stays manual after the contract and staff review.
- Documented in the PR §7 and §10.

---

**D8 — Pool creation. Approved.**
- Shared pools are migration-seeded singletons.
- `POST /ip-pools` accepts only `kind: "dedicated"`.
- At most one dedicated pool per tenant, enforced by `UNIQUE (tenant_id)` in the DB, plus the CHECK.

---

**D9 — Capacity waiting and reconciliation. Approved+.**
1. **`FULL`** (eligible IPs exist, all at their cap): delay to the next UTC midnight plus 0–300 s of jitter.
2. **`NONE`** (no usable IP): delay `send.ip_capacity_retry_seconds` (300).
3. Both use `moveToDelayed` + `DelayedError`, so **no BullMQ attempt is consumed**.

- **A — Impossible-to-fit:** see D3. Never left queued forever.
- **B — Long-queued monitoring (Rev. 3: threshold 24 h confirmed, N3; dedupe per message per continuous condition, §3.4-N3):**
  - New setting `send.queued_age_alert_hours` = **24**, confirmed by the user (N3, Rev. 3). No BRD value exists; this is the user's decision.
  - Every wait logs `send_ip_capacity_wait { messageId, tenantId, poolId, poolKind, reason: FULL|NONE|NOT_FIT, ageSeconds, delayMs }`.
  - The hourly scan (§10.4) finds `queued` messages older than the threshold.
  - **Rev. 4 (F1):** it alerts **once per message per continuous long-queued condition**, recorded durably in `send_message_alerts` (§3.4-N3). There is **no** daily re-alert: a message still queued on a later scan or a later UTC day never alerts again.
  - The aggregated `send_messages_queued_too_long` warning carries `{ newCount, totalCount, oldestAgeHours, byPool: [{ poolId, poolKind, count }], messageIds (≤ 50) }`.
  - The per-pool breakdown uses a Redis wait-marker `send:ipwait:<messageId> = poolId` (48 h TTL) written on each wait. It is best-effort and the total count never depends on it.
- **C — Delayed-job reconciliation (verified against code):**
  - The existing reconciler **does not lose** delayed jobs. Pass 1 (`send.jobs.ts:642-649`) skips `waiting`, `delayed`, `active` and `prioritized`, and re-adds a job only when BullMQ has none (or it is `completed`). A `failed` job is finalized as `failed`.
  - Before `moveToDelayed`, the worker releases its claim to `queued` (fenced), so the row is always visible to Pass 1.
  - **Worker restart:** a delayed job lives in Redis and resumes. A job that was active when the worker died is moved back by BullMQ's stalled-job checker, and an expired claim is recovered by Pass 2.
  - **Redis loss:** the job is missing, Pass 1 re-adds it (`delay = 0`), the worker re-evaluates and either delays again or sends. The reservation keys may be gone too. The counter then resets for the day (F-18 risk), but the message is never lost.
  - **Inconsistent state:** `moveToDelayed` throws (lock lost) → normal error path (one attempt). The row is already `queued`, so Pass 1 or the next attempt recovers it.
  - **Beyond 31 days:** covered by the durable scan (E).
- **D — Pool-exhaustion alert:** `send_ip_pool_exhausted` (warning), deduplicated per pool per hour via Redis `SET NX EX 3600`.
  - Payload `{ poolId, poolKind, reason, tenantId only when poolKind = dedicated }`.
  - It goes **only** to `alertSink` (staff and ops) and the logs. It is never sent to customers, so no tenant sees another tenant's data.
  - Shared-pool alerts carry no tenant identifiers.
- **E — 31-day partition boundary: addressed in §10.4.** The hourly durable scan `send-queued-age-scan` has no lower time bound and recovers both `queued` and expired-claim `sending` rows older than 31 days. An unlimited wait is safe only with this scan in place, and the scan is in scope.

---

**D10 — Warm-up idempotency. Approved.**
- The `system_locks` marker `send_ip_warmup:<UTC day>` is inserted in the same transaction as the steps.
- A second run on the same day changes nothing.
- A failed transaction rolls back both the marker and the steps.

---

**D11 — Status and pool moves. Approved+.**
- Pause, resume, retire (terminal) and pool moves that keep warm-up progress stay as proposed.
- **New safety preconditions for every move.** Rev. 3: kept as confirmed by N4, with `super_admin` required for tenant-changing moves:
  1. The IP is `paused`. Pausing first stops new selection.
  2. No `send_messages` row with `status = 'sending'` and `ip_id = <ip>` exists. Checked inside the move transaction with the `(status, created_at, id)` index. Otherwise 409 `IP_ADDRESS_IN_FLIGHT`.
  3. The target pool exists. A dedicated target re-checks that its tenant's Send account is `enterprise` under `FOR SHARE`.
  4. A required `reason` (1..500 chars).
- **Effects of a move:**
  - `pool_id` changes. The old tenant's link is removed simply because tenancy is carried only by `ip_pools.tenant_id`. The new link exists through the new pool.
  - The MTA-readiness version is bumped (D15). The IP cannot be selected again until the sync for the **new** pool completes and staff resume it.
  - **The old tenant cannot use the IP:** selection reads current pool membership, and the fenced `ip_id` assignment re-checks pool, status and readiness in the same statement.
  - Any stale Redis reservation for an old-tenant message no longer matches the candidates and is refunded or switched (D3).
  - **Warm-up state** (`warmup_day`, `daily_cap`) is **kept**, because reputation belongs to the IP.
  - **Today's counter** is **kept**, because it counts what physically went out from the IP today. The cap stays global per IP and day.
- **MTA sync after a move:** the outbox event `send.ip_address_changed` is followed by the sync job, which reads the **current** row. Older pending sync jobs for that IP converge to the latest state, because each job applies whatever the row holds at run time and the version compare-and-set (D15) ignores stale completions.
- **Audit:** `staff.send_ip_moved` with full `before` and `after`: `{ poolId, poolKind, poolTenantId, status, warmupDay, dailyCap, blocklisted, configurationVersion }`, plus `reason`. Recorded as follows:
  - If either side is a dedicated pool, one row per affected tenant (`tenantId` = the old tenant, and the new tenant), so each customer's audit shows the event for their own tenant.
  - Otherwise one row with `tenantId: null`.
- **Cross-tenant transfer: Rev. 3, N4 confirmed as Option C. `super_admin` only**, via the permission `ip_pools.transfer_dedicated`. `deliverability` is refused with 403. No cooldown. **O-2 resolved (Rev. 4):** any move whose source **or** target pool is `dedicated` (dedicated→dedicated, dedicated→shared, shared→dedicated) requires it. Shared→shared stays with `deliverability`. Route-level and service-level checks are described in §3.4-N4.

---

**D12 — FKs and retention. Approved.**
- `domain_id` is a plain column. `ip_id`, `ip_pools.tenant_id` and `ip_addresses.pool_id` use RESTRICT.
- No retention mechanism and no invented period.
- Unbounded growth is documented as a known operational risk (§15), with a follow-up recommendation (§16).

---

**D13 — Parallel-branch coordination. Rejected by the user.**
- All coordination content is removed.
- The plan follows the normal workflow and the branch name the user will provide.
- No other feature's work is modified or merged.

---

**D14 — Effects of blocklist results. Changed (domains are now blocked).**
- **IPs:** a confirmed listing sets `blocklisted = true` and the IP is never selected. The flag clears only when **every** required IP provider is conclusively clean in the same run. An inconclusive result keeps the current state.
- **Domains: blocked from sending.**
  1. **Existing status model:** investigated (F-19). It cannot hold this state safely, because the DNS loop rewrites `status` and restoring it would destroy verification states.
  2. **Mechanism:** a new nullable column `domains.send_blocklisted_at DATETIME(3)` (§7.4). It is not a new status, and `status` is never touched. Schema change explained in F-19. **Confirmed by N5-A (Rev. 3).**
  3. **Enforcement:** `evaluateSendable` additionally requires `send_blocklisted_at IS NULL`. That one function backs both:
     - `POST /v1/emails`, `/v1/emails/batch` and dashboard sends, via `findDomainByNameForTenant`. These return the new error `SEND_DOMAIN_BLOCKLISTED`.
     - The delivery worker, via `isDomainSendableForTenant`.

     `findDomainByNameForTenant` also returns `sendBlocklisted` so the API can return the distinct error. **Rev. 3 (N5-B confirmed):** already-queued messages wait with an hourly recheck and are `cancelled` once the block has lasted 24 h (§3.4-N5-B; O-3 resolved: terminal `cancelled`; O-4 resolved: future-scheduled messages included).
  4. **Stays blocked** while any required provider reports it listed **or** the result is inconclusive.
  5. **Restored** (`send_blocklisted_at = NULL`) only when **every** required domain provider is conclusively clean in one run.
  6. **Unrelated states are preserved:** `status`, `verified_at` and the DNS records are never written by this feature. Clearing the flag cannot make an unverified domain sendable, because `evaluateSendable` still applies every other condition.
  7. **Audit:** system actor (F-21). Actions `send.domain_blocklisted` and `send.domain_delisted`, with `tenantId = domain.tenantId` and before/after `{ sendBlocklistedAt, lists }`.
  8. **Idempotency:** the domain row is locked `FOR UPDATE` (L1, the only lock in that transaction). The transition and audit happen only when the flag actually changes. The staff alert is keyed by `previousCheckId`, so repeated hourly "still listed" results create no transitions and no duplicate alerts.
- The domain lister includes blocked domains (F-22).
- **Rev. 3:** Workspace mail is unchanged (N5-C, verified). Customer visibility and owner notification are confirmed (N5-D, §3.4-N5-D).

---

**D15 — MailServer sync. Approved+.**
- Outbox event, then the idempotent, retried `send-ip-sync` job.
- **Production prerequisite:** the real MTA must support registering and binding a source IP. Fake-adapter tests do not prove this (F-25).
- **Readiness gate (N6 confirmed, Rev. 3; full design in §3.4-N6):** an IP is selectable only when `confirmed_configuration_version = configuration_version`.
  - Every staff change or blocklist flip that affects MTA configuration increments `configuration_version` in its transaction.
  - The sync job reads the row (version `v`) and calls the versioned `setSendingIp(addr, config, v)`. On `applied`, or on `stale` where `getSendingIp` reports the current version, it runs `UPDATE … SET confirmed_configuration_version = v WHERE id = ? AND configuration_version = v AND confirmed_configuration_version < v`. A stale completion is ignored.
  - The worker's candidate query and the fenced `ip_id` assignment both require the versions to match.
  - **Residual window:** none for selection. Between an MTA-side change by another actor and our DB state there is no detection, which is a `[REAL-MS]` limitation.
  - The two columns are not in the Schema Lessons. Approved by N6 (Rev. 3).

---

**D16 — Staff alert locale. Approved.**
- `ar`, following the existing bilingual template conventions. Templates are seeded in ar and en, and staff alerts render `ar`.

---

**D17 — Audit of automatic changes. Approved.** Verified in code (F-21).
- IP blocklist and delist transitions are audited with `actor.kind = "system"`.
- Domain block and unblock transitions are audited the same way (D14).
- Warm-up steps are only logged, in pino `send_ip_warmup_step`.

### 3.3 N1–N6: user-confirmed decisions (Rev. 3, 2026-12-06)

| # | User decision (confirmed) | Implementation consequence | Design |
|---|---|---|---|
| **N1** | **Option 2: wait until capacity is enough.** No splitting across IPs or across days. The model stays one message → one IP → one MailServer submission. | A message whose `n` exceeds today's room stays `queued` and is reconsidered when capacity grows. The Rev. 2 "permanent misfit → `failed`" branch is **removed**. Never-fit: **O-1 resolved**, stays `queued` with a controlled recurring critical alert. | §3.4-N1, §3.4-O1 |
| **N2** | **Accept the exceptional over-count.** | Same-IP retries on the same day reuse the reservation. A reservation whose submission outcome is unknown is **never released**. A second IP may be reserved only in the unknown-outcome cross-IP retry case. | §3.2 D3 (unchanged), §3.4-N2 |
| **N3** | **Threshold: 24 hours.** | `send.queued_age_alert_hours = 24` (confirmed, no longer "proposed"). Detected by the hourly scan, so the alert fires between 24 h and about 25 h of eligible queue age. **Rev. 4:** one alert per message per continuous condition, recorded durably (`send_message_alerts` + outbox in one transaction). No daily or hourly repeat. | §3.4-N3 |
| **N4** | **Option C: only `super_admin` may move a dedicated IP between tenants.** All D11 safeguards are kept. No cooldown. | A new permission action `ip_pools.transfer_dedicated`, granted only to `super_admin` through `ALL_STAFF_ACTIONS` and absent from `deliverability`. The service checks it for every move whose source or target pool is dedicated (**O-2 resolved**). | §3.4-N4 |
| **N5-A** | Add `domains.send_blocklisted_at`, separate from DNS verification status. | §7.4 migration. Only the Send blocklist flow writes it, through the domains public boundary. `dns-check.service.ts` never reads or writes it (verified: it updates only `status`, `verifiedAt`, `ownershipVerifiedAt`, `nextCheckAt` and `lastCheckedAt`). | §3.4-N5 |
| **N5-B** | Messages of a blocked domain are not submitted. They wait and are rechecked hourly. If the domain stays blocked for 24 h, they are removed. | "Remove" = **terminal `cancelled`**, the existing cancel semantics, plus BullMQ job removal and payload deletion. The row is kept for history and purged later by the existing log retention. Hard delete is unsafe (reasons in §3.4-N5-B). **O-3 resolved:** soft delete as terminal `cancelled`. **O-4 resolved:** future-scheduled queued messages are included. | §3.4-N5-B |
| **N5-C** | Workspace Mail is unchanged. The block applies to Send only. | Verified: every consumer of `evaluateSendable` is Send-only (`email.service.ts` via `findDomainByNameForTenant`, `send.jobs.ts` via `isDomainSendableForTenant`). Workspace MTA sending comes from `status` in `mail.jobs.ts:500-510`, which is not touched. | — |
| **N5-D** | `SEND_DOMAIN_BLOCKLISTED`; a read-only `sendBlocklisted` field; an owner notification on the **transition** only. | The error code is added. The field is set only by the Send-facing domain wrappers (`getSendDomain`, `listSendDomains`), so Workspace `/api/v1/domains` is unchanged. Owner notification (Rev. 4, F4): **active owner only**, `in_app` plus exactly one external channel (`email`, or `sms` only when the owner has no email address), via a critical outbox listener with durable per-channel, transition-keyed dedupe. | §3.4-N5-D |
| **N5-E** | Clear the flag when a later check is conclusively clean. DNS verification state is never changed. Messages become eligible only after the clear **and** the normal checks. No repeat "blocked" notification. | Clear in the same transaction pattern as the block. Waiting messages are re-evaluated at their next hourly recheck, which runs the full preflight (tier, domain sendable, suppression, IP). | §3.4-N5-E |
| **N6** | **Version tracking.** | `ip_addresses.configuration_version` and `confirmed_configuration_version` (`BIGINT UNSIGNED`). Selection requires them to be equal. Confirmation follows the **existing versioned MailServer contract** (`setDomainRouting` / `setMailboxAccess`: server-side compare-and-set returning `applied` or `stale`, plus a `get…` returning the stored version). | §3.4-N6 |

### 3.3a Sub-decisions O-1…O-4: RESOLVED (Rev. 4, user-confirmed 2026-12-06)

| # | Status | Final decision | Implementation consequence |
|---|---|---|---|
| **O-1** | **RESOLVED (Option A)** | A message that can never fit (invariant broken) **stays `queued`**. A critical alert is raised and the condition is re-evaluated repeatedly, with **controlled deduplication**. Never automatically `failed` or `cancelled`. Never discarded. | §3.4-O1: the alert identifies the message and the capacity inconsistency without content. Recurrence key `(message_id, 'capacity_never_fit')` in `send_message_alerts`. At most one alert per 24 h (`send.never_fit_alert_interval_hours = 24`; the daily interval is taken from the Rev. 3 Option A text the user selected). The condition resets when the message reserves successfully or reaches a terminal status. |
| **O-2** | **RESOLVED (stricter reading)** | Any move whose source **or** target pool is `dedicated` (D→D, D→S, S→D) requires `ip_pools.transfer_dedicated`, which only `super_admin` has. S→S stays with `deliverability`. All D11 safeguards apply. | §3.4-N4, §5 (`permissions.ts`), §8, tests T-N4-M1…M10. |
| **O-3** | **RESOLVED (soft delete)** | After 24 h of continuous block: terminal `cancelled`, payload deleted, BullMQ job removed, row and history kept, existing retention purges it later. No hard delete. | §3.4-N5-B. Claim-fenced and race-safe. A cancelled message can never be submitted (claims require `status = 'queued'`). |
| **O-4** | **RESOLVED (Option A)** | Cancel **all** queued messages of the domain, including future-scheduled ones. | The sweep has no `scheduled_at` predicate. The worker path, cleanup and tests all follow the same rule (§3.4-N5-B). |

**Recipient scope (confirmed, unchanged):** N5-D notifies the **owner only**. The existing domain-alert convention notifies owner and admin users. The plan intentionally does **not** add admins.

No open sub-decisions remain. Architecture limitations are listed in §15 and §16.

### 3.4 Design detail for N1–N6 (Rev. 3) and O-1…O-4 (Rev. 4)

**N1 — Waiting for capacity, and the race with warm-up.**
- `reserve` returns one of `OK`, `FULL` (an eligible IP exists whose current cap ≥ `n` but its remaining room today < `n`), `NOT_FIT` (every eligible IP's **current** cap < `n`, but the ceiling ≥ `n`), `NONE` (no eligible IP), or `NEVER_FIT` (O-1 resolved, handled per §3.4-O1: wait `send.ip_capacity_retry_seconds` and raise the controlled alert).
- Delays:
  - `FULL` → the next UTC midnight plus jitter. Counters roll over at midnight.
  - `NOT_FIT` → depends on warm-up, so it must not wake **before** the day's warm-up step. If today's warm-up marker `system_locks('send_ip_warmup:<today>')` already exists, delay to the next UTC midnight + 10 min + 0–300 s of jitter. Otherwise (the step hasn't run yet, or the worker was down), delay `send.ip_capacity_retry_seconds` (300 s) and check again. This removes the race where a message wakes at 00:01, before the 00:05 step, and loses a whole day.
  - `NONE` → 300 s.
- Every wait releases the claim to `queued` (fenced) **before** `moveToDelayed`, so no attempt is consumed.

**N2 — Reservations and retries.** This is the D3 reservation model, now confirmed.
- Same IP, same day → reused, with no increment.
- `submitted = 1` with an unknown outcome → never refunded.
- A switch reserves on the new IP while the old one keeps its units.
- A not-submitted reservation is refunded only when the worker switches IP inside `reserve`.
- Before switching on an unknown outcome, the worker runs the existing `getSubmissionStatus` probe. If the probe says `accepted`, it finalizes as `sent` and no second reservation is made.

**N3 — Long-queued alert and durable dedupe (Rev. 4, F1 + durable-dedupe correction).**
- **Age** = `UTC_NOW − COALESCE(scheduled_at, created_at)`, so a future-scheduled message is not "long-queued" before it is due.
- **Condition:** a message whose status is `queued` at scan time and whose age is above `send.queued_age_alert_hours` (24, confirmed).
  - The condition **lasts** while the message is non-terminal. Brief `sending` claims between capacity waits do **not** end it, because the waits release back to `queued` and the age is not reset.
  - It **ends** when the message reaches a terminal status (`sent`, `failed`, `cancelled`, `suppressed`, and so on). Terminal statuses never return to `queued` in the current state model (verified: no code path re-queues a terminal row).
  - So one message has **at most one** N3 condition, and therefore at most one N3 alert.
  - If a future feature ever re-queues a terminal message, it must delete that message's `queued_24h` ledger row so a new condition can alert. This is noted for future work.
- **Durable mechanism (review of existing options):**
  - `notifications.dedupe_key` (UNIQUE) is rejected. It belongs to notification rows sent to users, and the N3 alert goes to the ops alert sink, not to a user. Using it would also mean one notification row per message per staff member.
  - `outbox_events` is rejected because its ids are random (`outbox.add`), so it has no natural dedupe key.
  - `audit_log` is rejected because it has no unique key.
  - Redis `SET NX` markers are rejected as the primary mechanism, because they are lost with Redis.
  - **Chosen:** a small new **durable ledger `send_message_alerts`** (§7.4).
- **Transaction boundary (crash-safe):** the scan runs inside `withSendSystemLock("send_queued_age_scan")`, single runner. For each page of ≤ 200 candidates, **one transaction** does:
  1. For each candidate: `SELECT id FROM send_messages WHERE tenant_id = ? AND id = ? AND created_at = ? AND status IN ('queued','sending') FOR SHARE`, which locks the message row so retention cannot delete it concurrently (§3.4-L). If no row comes back (the message became terminal or was purged), skip it. Otherwise run `INSERT IGNORE INTO send_message_alerts (message_id, alert_type, first_alerted_at, last_alerted_at, alert_count) VALUES (?, 'queued_24h', NOW(3), NOW(3), 1)` and collect the ids whose `affectedRows = 1` as "new".
  2. If any are new, `outbox.add(tx, "send.messages_queued_too_long", { messageIds: [...new], newCount, oldestAgeHours, scanAt })`.
  3. Commit.
  - A crash before commit leaves no ledger row and no event, so the next scan retries and nothing is duplicated.
  - After commit, the ledger row permanently suppresses re-alerts.
- **Emission:** a critical outbox listener calls `alertSink.sendAlert({ name: "send_messages_queued_too_long", severity: "warning", data })`.
  - The per-pool breakdown is computed in the listener from the best-effort `send:ipwait:*` markers. If those are missing, `byPool` is empty and the counts are unaffected.
  - Message content is never included.
- **Guarantees (no exactly-once claim):**
  - *Alert creation and dedupe* are **durable and exactly-once per message**, enforced by the ledger PK and the same-transaction outbox write.
  - *Emission* is **at-least-once**, through outbox relay retries. A relay redelivery after a listener failure can emit the same log alert twice. `alertSink` today is a log sink, so this is a duplicate log line, not a duplicate email.
- **Retention:** see §3.4-L. Ledger rows are deleted in the same transaction as their message by the only message-deletion path. No new retention period.
- **Logical vs physical end:** the N3 condition ends **logically and immediately** when the message becomes terminal. No further N3 decision can happen, because the scan only considers `queued` rows and the `FOR SHARE` check rejects terminal ones. The row is kept only as history until retention **physically** deletes it with the message.
- **This is the only N3 alert.** The §10.4 scan emits no other long-queued alert (Rev. 5, F1).
- **Residual risk:** none for dedupe across Redis loss or restarts. The Rev. 3 "lost Redis marker → repeat alert" risk is **eliminated**.

**O-1 — Never-fit critical alert: controlled recurrence (Rev. 4). This is a separate policy from N3.**
- **Trigger:** `reserve` returns `NEVER_FIT` in the delivery worker.
- **Message state:** after the decision below, the message returns to `queued` and is re-evaluated every `send.ip_capacity_retry_seconds` (300 s). It is never automatically `failed` or `cancelled`.
- **Recurrence key:** `(message_id, alert_type = 'capacity_never_fit')` in `send_message_alerts`.
- **Interval:** `send.never_fit_alert_interval_hours` = **24**.
- **Exact sequence (Rev. 5).** The worker owns the claim (`status = 'sending'`, `claim_token = T`, obtained by the existing claim) from the start of step 1 until step 2e commits:
  1. `reserve()` returns `NEVER_FIT`. This is a Redis evaluation, makes no DB change, and reserves nothing.
  2. **One DB transaction:**
     - a. **Ownership fence and message lock:** `SELECT status, claim_token FROM send_messages WHERE tenant_id = ? AND id = ? AND created_at = ? FOR UPDATE`. If `status ≠ 'sending'` or `claim_token ≠ T`, roll back and stop with no alert decision. This is the existing "ownership lost" path: whoever owns the message now makes the decision.
     - b. **Ledger lock:** `SELECT last_alerted_at, alert_count FROM send_message_alerts WHERE message_id = ? AND alert_type = 'capacity_never_fit' FOR UPDATE`. Lock order: `send_messages` → `send_message_alerts`, the same order as N3 and retention (§3.4-L).
     - c. **Decision:** if the row is missing → INSERT (`alert_count = 1`) and alert. If `last_alerted_at ≤ NOW(3) − 24 h` → UPDATE (`last_alerted_at = NOW(3)`, `alert_count + 1`) and alert. Otherwise there is no alert and no ledger write.
     - d. **Outbox:** if alerting, `outbox.add(tx, "send.message_capacity_never_fit", { messageId, tenantId, poolId, poolKind, recipientCount, ceiling, scheduleLast, maxActiveCap, alertCount })`.
     - e. **Fenced release:** `UPDATE send_messages SET status = 'queued', claim_token = NULL, claimed_until = NULL WHERE tenant_id = ? AND id = ? AND created_at = ? AND status = 'sending' AND claim_token = T`. It must affect exactly 1 row, otherwise roll back.
     - f. **COMMIT.** The decision, the ledger write, the outbox event and the release are **atomic**: either all of them happen or none.
  3. **After commit only:** `job.moveToDelayed(now + retrySeconds + jitter, token)`, then throw `DelayedError`. The claim is **no longer held** at this point, and nothing in this step relies on it.
- **Why there are no duplicate or lost decisions:**
  - **Duplicate jobs:** the BullMQ `jobId` is the message id, so there is normally only one job. A stalled or duplicate run must first win the claim (`queued → sending`), which is impossible while another worker holds it. A run that claims after step 2f re-evaluates, and its decision is gated by the ledger row (inside 24 h → no alert).
  - **Overlapping workers:** the step 2a `FOR UPDATE` on the message row plus the claim-token check serialize them. Only the current owner can commit a decision and a release. A worker whose claim was taken over (lease expired, then reconciler Pass 2 released it) fails step 2a or 2e and rolls back. It writes nothing.
  - **Crash before 2f:** the transaction rolls back, with no ledger change and no outbox event. The claim stays until the lease expires, reconciler Pass 2 releases it, and the next evaluation makes the decision. Nothing is lost.
  - **Crash after 2f, before step 3:** the message is already `queued` and the alert decision is committed. BullMQ's stalled-job check re-runs the job, which re-claims and re-evaluates. The ledger row (fresh `last_alerted_at`) suppresses a second alert. If the job itself is missing, reconciler Pass 1 re-adds it.
  - **`moveToDelayed` fails (lock lost):** the existing error path runs (one attempt consumed). The message is `queued` and recovered by Pass 1. The ledger state is already committed.
- **Emission:** a critical listener calls `alertSink.sendAlert({ name: "send_message_exceeds_ip_capacity", severity: "critical", data })`. It identifies the message, the pool and the numeric inconsistency (`recipientCount` > `ceiling`), never the content. Emission is at-least-once.
- **Reset semantics (Rev. 5):**
  - **(a) Successful reservation: immediate, physical reset.** The fenced `ip_id` assignment becomes one short transaction:
    1. `UPDATE send_messages … SET ip_id` (claim-fenced plus pool, eligibility and readiness `JOIN`, as before).
    2. If 1 row was affected, `DELETE FROM send_message_alerts WHERE message_id = ? AND alert_type = 'capacity_never_fit'`. This is a primary-key point delete, and a no-op when no row exists.
    3. COMMIT.
    - The reset is deterministic and has no Redis or job-data dependency (the Rev. 4 `neverFitAlerted` job flag is **removed**).
    - A later never-fit episode for the same message has no row, so it alerts immediately.
    - It **never** touches the `queued_24h` row.
  - **(b) Terminal status: immediate, logical end.** Once the message is `sent`, `failed`, `cancelled` or `suppressed`, no further O-1 decision can happen, because decisions are made only while the worker owns the claim of a non-terminal message, and terminal statuses never return to `queued`. No waiting for retention is involved. The row stays only as history and is **physically** deleted by retention together with the message (§3.4-L).
- **Not conflated with N3:** a never-fit message also gets its single N3 `queued_24h` alert once it is 24 h old. The two `alert_type`s are independent rows.

**§3.4-L — `send_message_alerts` ledger: integrity and retention guarantees (Rev. 5).**
- **Why there is no FK:** `send_messages` is a partitioned InnoDB table, and MySQL supports neither foreign keys **on** partitioned tables nor foreign keys **referencing** them. It also has a composite primary key `(id, created_at)`. The ledger therefore keeps a plain `message_id`, the same rule as `send_events` and `webhook_event_dispatches` (§2 F-14, `prisma/README.md`). Integrity is enforced by the application through the two rules below.
- **Rule 1: no orphan at insert time.** Every ledger insert or update runs in a transaction that first locks the parent message row:
  - N3 uses `FOR SHARE` and requires `status IN ('queued','sending')`.
  - O-1 uses `FOR UPDATE` plus the claim-token fence.
  - The reset delete runs after the fenced `UPDATE` of the message row in the same transaction.
  - Retention selects its batch with `FOR UPDATE` and only takes `status NOT IN ('queued','sending')` rows. So a ledger write and the deletion of the same message serialize on the message row. Either the write commits first (and retention deletes the row afterwards), or retention commits first (and the write's existence check finds no row and skips).
- **Rule 2: no orphan at deletion time.** The **only** path that deletes `send_messages` rows is `SendLogRetentionService → event.repository.ts deleteExpiredBatch`. This was verified on local `origin/main` `721d758`, and must be re-verified on the fetched base when the branch is created.
  - Its single transaction already selects the batch `FOR UPDATE`, deletes webhook rows, then `send_events`, then `send_messages`.
  - **Rev. 5:** in that same transaction, `DELETE FROM send_message_alerts WHERE message_id IN (<batch ids>)` runs **before** `DELETE FROM send_messages`.
  - Commit or rollback is atomic, so a message and its ledger rows disappear together or not at all.
  - The ledger never needs its own retention period.
- **Paths that do not delete messages:** customer cancel, N5-B soft delete (`cancelled`), worker finalization and the reconciler all change the status only. Their ledger rows remain until retention removes the message.
- **Future deletion paths:** no `DROP`/`TRUNCATE PARTITION` or other bulk delete exists today. Any future path that deletes `send_messages` rows (for example partition drops) **must** delete the matching ledger rows in the same transaction, or first. This is noted in §16.
- **Independence of the two alert types:**
  - The primary key is `(message_id, alert_type)`.
  - N3 only ever inserts `queued_24h` (and never updates it).
  - O-1 only inserts or updates `capacity_never_fit`.
  - The O-1 reset deletes only `capacity_never_fit`.
  - Only retention deletes both, together with the message.
  - A message can therefore hold one N3 row and one O-1 row at the same time, each with its own lifecycle.

**N4 — Dedicated IP transfer authorization.**
- The route stays `requireStaffCan("ip_pools.manage")`.
- **Defense in depth (Rev. 4, F3).** The service function `moveIp(ctx, ...)` itself asserts, so calling it from anywhere other than the route cannot bypass authorization:
  1. `ctx.actor.kind === "staff"` and `staffCan(role, "ip_pools.manage")`, else 403.
  2. Inside the move transaction, after locking the source and target pools and the IP: `involvesDedicated = source.kind === "dedicated" || target.kind === "dedicated"` (**O-2 resolved**). If true and `!staffCan(role, "ip_pools.transfer_dedicated")` → **403 `FORBIDDEN`** before any write.
  - The pool kinds are read from the locked DB rows, never from the request.
- **Permission matrix:** `ip_pools.transfer_dedicated` is in `ALL_STAFF_ACTIONS` (`super_admin`) only and is absent from the `deliverability` set. `permissions.test.ts` asserts that no role other than `super_admin` has it.
- All D11 safeguards are unchanged:
  - paused
  - no in-flight `sending` messages on the IP
  - valid target, with the target's enterprise tier re-checked under `FOR SHARE`
  - a required `reason`
  - warm-up and today's counter kept
  - pool membership re-checked in `reserve` candidates and in the fenced `ip_id` assignment
  - one audit row per affected tenant with full before/after
- `configuration_version` is incremented, so the IP stays unselectable until the MailServer confirms the new pool **and** staff resume it.
- No cooldown.

**N5-B — Blocked-domain waits and the 24-hour expiry.**
- **Worker preflight**, which replaces today's permanent fail for non-sendable domains only when the reason is the block:
  - A new `domains.public` read returns `{ sendable, sendBlocklistedAt }`.
  - Not blocked and not sendable → today's `SEND_DOMAIN_NOT_VERIFIED` permanent fail (unchanged).
  - Blocked and `now − sendBlocklistedAt < 24 h` → release the claim (fenced), then `moveToDelayed(now + 1 h + jitter)`. No attempt is consumed.
  - Blocked and ≥ 24 h → finalize the claim-fenced message to `cancelled` with no event, delete the payload, and return without retrying. This adds `"cancelled"` to the allowed statuses of `finalizeClaimedMessageWithEvent`.
- **Pre-submit re-check:** right after the fenced `ip_id` assignment and before `MailServer.submit`, the worker re-reads the block. If the domain is now blocked, it refunds the reservation (`submitted = 0`) and waits as above. This narrows the race to the time between that read and the MTA accepting the message, which is milliseconds. Documented as a residual risk.
- **Expiry sweep** (inside the hourly `send-blocklist-check`, after the domain checks): for each domain with `send_blocklisted_at ≤ now − 24 h`, page through `send_messages WHERE tenant_id = ? AND domain_id = ? AND status = 'queued'` by keyset (200 rows) and run a fenced `UPDATE … SET status = 'cancelled' WHERE id = ? AND tenant_id = ? AND created_at = ? AND status = 'queued'` in short batch transactions.
  - After commit: remove each BullMQ job (best effort) and delete each payload.
  - The orphan cleanup job deletes payloads of terminal messages as a safety net.
  - Audit: one system-actor row per domain per run, `send.messages_cancelled_domain_blocklisted`, with `tenantId = domain.tenantId` and `{ domainId, count, messageIds (≤ 100) }`.
  - Quota: the existing cancel rule refunds only within the same UTC quota day (`cancelScheduledMessage`). After 24 h no refund applies, and no new rule is added.
- **Race protection:**
  1. The sweep only changes `queued` rows. A worker that already claimed the message (`sending`) is untouched, and that worker cancels it itself through its own preflight.
  2. A worker can only claim a message with `status = 'queued'`. After the sweep commits, claims fail (0 rows) and a late-firing delayed job does nothing.
  3. The worker's `cancelled` finalize is claim-fenced. The sweep and the worker can never both write.
  4. A clear that commits before the sweep's batch makes the sweep skip that domain (re-read under the domain row's `FOR SHARE`).
- **O-4 (resolved, Rev. 4, F5): all queued messages, including future-scheduled ones.**
  - The sweep query has **no `scheduled_at` predicate**.
  - A future-scheduled message is not claimable by a worker (the claim requires `scheduled_at <= now`), so the sweep is the path that cancels it.
  - Its delayed BullMQ job is removed in the post-commit cleanup. If removal fails, the job fires later, the claim finds `status = 'cancelled'` and affects 0 rows, and nothing is sent.
  - The payload is deleted post-commit, with orphan cleanup as the safety net (terminal status).
  - The worker preflight applies the same rule to due messages (block ≥ 24 h → claim-fenced `cancelled`).
  - A domain cleared **before** its 24 h threshold is never swept, because the sweep selects only domains with `send_blocklisted_at ≤ now − 24 h`, re-read under `FOR SHARE`.
- **Soft delete (O-3 resolved):** the row is kept with status `cancelled`. Events, idempotency and quota history stay consistent. Normal log retention removes the row later, together with its `send_message_alerts` rows.
- **Customer view:** the message status becomes `cancelled`. No webhook is sent, because there is no cancelled event type (unchanged). The 24 h "long-queued" staff alert may fire earlier for the same messages, as intended.

**N5-D — Owner notification (Rev. 4, F4: grounded in the existing notification code).**
- **Verified in code:**
  - `notify()` supports the `email`, `sms` and `in_app` channels.
  - SMS goes through `smsSender` (WhySMS in production, a log sender when `SMS_PROVIDER=fake`). Email goes through `EmailSender`.
  - `in_app` requires both `tenantId` and `userId`.
  - A missing destination is **skipped with a warning** (`notification_skipped`) and returns `null`; it is not an error.
  - Delivery runs on the notifications queue with a claim (`queued → sending`) and BullMQ retries up to `maxAttempts`, after which the row is `failed`.
  - `notifications.dedupe_key` is UNIQUE and durable. On a dedupe collision, a non-failed existing row is returned unchanged. A `failed` row is **reclaimed for one more delivery attempt** (existing behaviour).
  - The domain-alert convention (`dns-check.service.ts:notifyRecipients`) is: email if `email !== null`, else SMS if a phone exists, **plus** `in_app`.
  - `findTenantOwnerUser` does **not** filter by status, and `findActiveTenantUsersByRoles` returns neither phone nor locale.
- **Owner resolution (owner only, confirmed):** a new read-only `identity.public` function `findActiveTenantOwnerContact(tenantId)` → `{ id, email, phone, locale } | null`, with `role = 'owner' AND status = 'active'`. This is the smallest addition. No admins.
- **Event:** in the block-transition transaction, `outbox.add(tx, "send.domain_send_blocklisted", { domainId, tenantId, transitionCheckId })`. It is written **only** on the NULL → set transition. `transitionCheckId` is the id of the `blocklist_checks` row that caused the transition, so it is durable and unique per transition.
- **Critical listener behaviour:**
  1. Resolve the owner. If null (no active owner) → log `send_domain_block_owner_unavailable` (warning) and acknowledge without retrying. The staff alerts (D14) still fire separately.
  2. **Channels:**
     - **`in_app` always.**
     - **Exactly one external channel:**
       - `email` if `email` is a non-empty string;
       - otherwise `sms` **only if** `phone` is non-empty;
       - otherwise none (logged).
     - This is the documented fallback condition, taken from the existing convention.
     - **No runtime fallback:** if an email is attempted and later fails delivery, SMS is **not** tried. That could double-notify, and the existing architecture has no cross-channel fallback.
  3. Template `send.domain_blocklisted_owner`, seeded for `email` (subject + body), `sms` (body) and `in_app`, in ar and en. The owner's `locale` is used. Vars `{ domain, lists, expiresInHours: 24 }`.
  4. Per-channel durable dedupe key: `sha256("send-domain-block|<channel>|<tenantId>|<ownerId>|<domainId>|<transitionCheckId>")`, which is 64-hex and so is stored as-is for `in_app` and hashed by `notify()` for email and SMS. The same transition always gives the same key, so an outbox redelivery cannot create a second row on any channel.
- **Guarantees (no exactly-once external claim):**
  - **Notification creation** is idempotent per transition and channel (UNIQUE key).
  - **External email and SMS delivery** is **at-least-once with bounded retries**. A crash after the provider accepted but before the status update can resend. Final failures stay `failed`, and only an outbox redelivery of the same transition would reclaim them.
  - **In-app** has no external provider: the row is the delivery.
- **Repeated observations:** an hourly "still listed" result writes no event, so there is no notification. A clear followed by a new listing is a new transition with a new `transitionCheckId`, so it notifies once more. No "unblocked" notification is sent (not requested).
- **Edge:** if ownership changes between a listener failure and its redelivery, the new owner's key differs, so the new owner may also be notified. Bounded and documented.
- **Limitation:** none blocking. SMS is supported. If the owner has neither email nor phone, only `in_app` is created.

**N5-E — Clearing the block.**
- The block is cleared when every required domain provider is conclusively clean in one run: under the domain row lock, set `send_blocklisted_at = NULL`, write a system audit `send.domain_delisted`, and send no owner notification.
- The worker's blocked-domain waits are hourly, so a waiting message is re-evaluated at most about 1 h after the clear. At that point it runs the full normal preflight: `assertCanSend`, `evaluateSendable` (status, SPF and DKIM still required), suppressions, then IP reservation. Clearing the block can never make an unverified domain sendable.

**N6 — Version-tracked MailServer confirmation.** Grounded in the existing contract in `mail-server.interface.ts` (around lines 220–245 and 376–440).
- **Interface** (replaces Rev. 2's `setSendingIp`):
  - `setSendingIp(address, config: { poolId, poolKind, enabled }, version: bigint): Promise<{ applied: true } | { applied: false; reason: "stale" }>`
  - `getSendingIp(address): Promise<{ version: bigint; config } | null>`
  - Normative contract, copied from `setMailboxAccess`:
    - The server stores the config and version only if `version ≥ stored`, atomically.
    - Equal versions carry identical configs.
    - Both are stored durably.
  - The fake implements this in memory and has failure injection, like the existing fake methods.
- **DB columns:**
  - `configuration_version BIGINT UNSIGNED NOT NULL DEFAULT 1` and `confirmed_configuration_version BIGINT UNSIGNED NOT NULL DEFAULT 0`.
  - `CHECK (confirmed_configuration_version <= configuration_version)`.
  - `BIGINT UNSIGNED` matches `domain_routing_state.version`.
  - Not in the Schema Lessons. This deviation is explicitly approved by N6.
- **Bumps:** `configuration_version` is incremented in the same transaction as any change to an MTA-relevant field: pool (id or kind), status (`enabled` = warming or active), or `blocklisted`. Warm-up steps (`daily_cap`, `warmup_day`) do **not** bump it, because the cap is enforced by Send and is not pushed to the MTA.
- **Sync job `send-ip-sync`** (provisioning queue, jobId `send-ip-sync:<ipId>:<version>`):
  1. Read the row to get `v` and the current config.
  2. Call `setSendingIp(addr, config, v)`.
  3. If `applied` → confirm with a compare-and-set: `UPDATE ip_addresses SET confirmed_configuration_version = v WHERE id = ? AND configuration_version = v AND confirmed_configuration_version < v`.
  4. If `stale` → call `getSendingIp`. If the stored version equals the DB's **current** `configuration_version`, confirm that version with the same compare-and-set. Otherwise do nothing, because a newer job owns it.
  5. On an error or timeout → throw (BullMQ retries). Readiness stays false.
- **Properties:**
  - A delayed or out-of-order job for an old version never confirms: the server rejects it as stale, and the compare-and-set requires an exact version match.
  - A newer change makes the IP unready right away, because the bump raises `configuration_version` above the confirmed value.
  - A lost outbox or job is recovered by **`send-ip-sync-reconcile`** (maintenance, `*/10 * * * *`), which re-enqueues the sync for any IP where confirmed < configuration and is not retired.
- **Selection:** both the `reserve` candidate query and the fenced `ip_id` assignment require `confirmed_configuration_version = configuration_version`.
- **Staff view:** `mtaReady` on `GET /ip-addresses`.
- **Production prerequisite:** the real adapter must implement this contract (atomic, durable, versioned). Until then `MAIL_SERVER_PROVIDER=real` stays unimplemented (F-25).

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
| `src/modules/send/ip-pools/ip-capacity.lua.ts` | Atomic Lua scripts `reserve` (per-message reservation reuse, switch, pick), `markSubmitted` and `refund` (§3.2 D3, §10.2). |
| `src/modules/send/ip-pools/ip-selection.service.ts` | Worker-side pool resolution and IP choice (`pickIpForMessage`, `refundIpCapacity`). |
| `src/modules/send/ip-pools/warmup.service.ts` | Daily warm-up step (D10). |
| `src/modules/send/ip-pools/blocklist.service.ts` | DNSBL query-name building, answer interpretation (D5), per-target persistence, delist logic, outbox. |
| `src/modules/send/ip-pools/ip-pool.jobs.ts` | `runIpWarmup`, `runBlocklistChecks`, `processIpSyncJob`, plus listeners `send.ip_address_changed` and `send.blocklist_listed`. Kept separate so `send.jobs.ts` does not grow further. Exported via `send.jobs.ts`/`index.ts`. |
| `src/modules/send/ip-pools/queued-age-scan.service.ts` | **Rev. 2 (D9-B/E):** hourly durable scan of `queued` and expired `sending` rows with no lower time bound. It reuses the Pass 1 and Pass 2 per-row handlers (extracted, not duplicated), and runs the long-queued count and alert. |
| `src/modules/send/ip-pools/dnsbl.providers.ts` | **Rev. 2 (D5):** provider configuration parsing and validation, per-resolver classification, and aggregation. |
| `prisma/migrations/20261203120100_domains_send_blocklisted_at/migration.sql` | **D14, N5-A confirmed:** `ALTER TABLE domains ADD COLUMN send_blocklisted_at DATETIME(3) NULL` (INSTANT). Separate migration so the domains-owned change stays isolated. Prepared only. |
| `src/modules/send/ip-pools/ip-pool.routes.test.ts`, `ip-selection.service.test.ts`, `warmup.service.test.ts`, `blocklist.service.test.ts`, `queued-age-scan.service.test.ts`, `dnsbl.providers.test.ts` | Tests (§12). |

### 5.2 Fill (existing empty stubs)
`ip-pool.schemas.ts`, `ip-pool.repository.ts`, `ip-pool.service.ts`, `ip-pool.controller.ts`, `ip-pool.routes.ts`, `ip-pool.service.test.ts`.

### 5.3 Modify
| File | Change |
|---|---|
| `prisma/schema/send.prisma` | Enums `IpPoolKind` and `IpAddressStatus`; models `IpPool`, `IpAddress`, `BlocklistCheck` (no relation for `domainId`); doc comments for the CHECKs. |
| `prisma/schema/identity.prisma` | Back-relation `Tenant.ipPools IpPool[]`. |
| `prisma/README.md` | Document the CHECKs, RESTRICT FKs (3823 rationale), plain `domain_id`, and the migration seed. |
| `prisma/seed/platform.seed.ts` | Settings:<br>• `send.warmup_schedule` (provisional, `TODO(ops)`, D2)<br>• **`send.dnsbl_ip_providers`** and **`send.dnsbl_domain_providers`** (provider objects with listed and error codes, D5; these replace the Rev. 1 plain zone lists)<br>• `send.tier_ip_pools` (D1)<br>• `send.dnsbl_resolvers` (`[]`)<br>• `send.ip_capacity_retry_seconds` (300)<br>• **`send.queued_age_alert_hours`** (24, proposed, N3)<br>Email templates `send.ip_blocklisted` and `send.domain_blocklisted` (ar + en, rendered `ar`, D16). **Rev. 3:** `send.queued_age_alert_hours` = **24 (confirmed, N3)**. Owner template `send.domain_blocklisted_owner` (channels email, sms, in_app; ar + en; user locale; N5-D). **Rev. 4:** setting `send.never_fit_alert_interval_hours` = 24 (O-1). |
| `prisma/seed/catalog.seed.ts` | `dedicated_ip` add-on (D7). `AddonSeed.isActive?` (default true for existing add-ons, so their behaviour is unchanged). |
| `src/core/db/tenant-scope.ts` | Add `"IpPool"`, `"IpAddress"`, `"BlocklistCheck"` to `PLATFORM_GLOBAL_MODELS`. **Rev. 4:** add `"SendMessageAlert"` (no `tenant_id`; reached only by message id from system jobs). |
| `src/modules/send/events/event.repository.ts` | **Rev. 4/5:** in `deleteExpiredBatch`'s existing transaction, `DELETE FROM send_message_alerts WHERE message_id IN (<batch ids>)` **before** `DELETE FROM send_messages` (§3.4-L). Existing retention periods and batch selection are unchanged. |
| `src/modules/send/emails/email.repository.ts` (Rev. 5) | `assignIpToClaimedMessage` becomes a short transaction: the fenced `ip_id` `UPDATE`, then, if 1 row was affected, a point delete of the `capacity_never_fit` ledger row (O-1 reset). New `recordNeverFitAndRelease(id, tenantId, createdAt, claimToken, payload)`, which runs the single §3.4-O1 step-2 transaction (fence, ledger lock and decision, outbox, fenced release). New `recordQueuedAlerts(candidates)`, which runs the §3.4-N3 transaction (the `FOR SHARE` existence check plus `INSERT IGNORE` plus outbox). |
| `prisma/schema/send.prisma` (additional, Rev. 4) | Enum `SendMessageAlertType { queued_24h capacity_never_fit }` and model `SendMessageAlert` (§7.4), with no relation to the partitioned `send_messages`. |
| `src/core/errors/{error-codes,messages.en,messages.ar}.ts` | New codes (§11.1). |
| `src/core/events/events.ts` | **Rev. 3:** `send.domain_send_blocklisted { domainId, tenantId, transitionCheckId }` (owner notification, N5-D). `send.ip_address_changed { ipId, configurationVersion }` and `send.blocklist_listed { checkId, targetType: "ip"\|"domain", targetId, target, listName, previousCheckId }`. |
| `src/core/queue/schedules.ts` | `send-ip-warmup` (`5 0 * * *`, after UTC midnight), `send-blocklist-check` (`35 * * * *`, D4; also runs the N5-B 24 h expiry sweep), **`send-queued-age-scan` (`50 * * * *`, D9-B/E, N3)** and **`send-ip-sync-reconcile` (`*/10 * * * *`, N6)** on `maintenance`. |
| `src/integrations/dns/dns-resolver.interface.ts`, `public.resolver.ts`, `fixture.resolver.ts`, `fixture.resolver.test.ts` | `resolveA`. Fixture: `a` map in `dns.json`, `setA`, `setResolverA`, and error overrides (reusing `simulateError`/`setResolverError`). |
| `src/integrations/mail-server/mail-server.interface.ts`, `fake.mail-server.ts`, `index.ts`, `fake.mail-server.test.ts` | **Rev. 3 (N6):** versioned `setSendingIp(address, config, version)` → `{ applied } \| { applied: false, reason: "stale" }` and `getSendingIp(address)`, with the normative compare-and-set contract copied from `setMailboxAccess`. Also `SubmitMessageInput.sourceIp?: string`. The fake records registered IPs and the `sourceIp` of each submit, rejects (`MailServerValidationError`) a `sourceIp` registered as disabled, and is cleared by `reset()`. |
| `src/modules/send/send.jobs.ts` | `processSendDeliveryJob(job, deps, token?)`: step 3c IP choice, fenced `ip_id` write, `markSubmitted`, `sourceIp` on submit, refund on definitive non-acceptance, `DelayedError` wait (D9) with warm-up-aware `NOT_FIT` delays (§3.4-N1), and the never-fit handling (O-1 resolved: stays `queued`, 300 s re-evaluation, a ledger-controlled critical alert at most every 24 h, reset on a successful reservation). **Rev. 3 domain check (N5-B):** a blocked domain under 24 h → release and delay 1 h; ≥ 24 h → claim-fenced `cancelled` and payload deletion; plus a pre-submit block re-check. New deps: `pickIp`, `refundIp`, `markIpSubmitted`. Extract Pass 1 and Pass 2 per-row handlers into exported helpers for reuse by the durable scan, with no behaviour change. |
| `src/modules/send/emails/email.repository.ts` | `assignIpToClaimedMessage(id, tenantId, createdAt, claimToken, ipId, expectedPoolId)`: a claim-fenced `UPDATE send_messages sm JOIN ip_addresses ia ON ia.id = ? SET sm.ip_id = ? WHERE … sm.status = 'sending' AND sm.claim_token = ? AND ia.pool_id = ? AND ia.status IN ('warming','active') AND ia.blocklisted = 0 AND ia.confirmed_configuration_version = ia.configuration_version`. **Rev. 2:** `findAgedQueuedOrSendingMessages(cursor, limit)` with no lower time bound (D9-E), `countQueuedOlderThan(hours)`, and `hasInFlightForIp(ipId)` (D11). |
| `src/modules/send/emails/email.service.ts` | **Rev. 2 (D14):** map `sendBlocklisted` from `findDomainByNameForTenant` to `403 SEND_DOMAIN_BLOCKLISTED` on single, batch and dashboard sends. |
| `src/modules/send/domains/send-domain.service.ts` (+ public API domain DTOs) | Read-only `sendBlocklisted` field (N5-D confirmed), set in the Send-facing `getSendDomain`/`listSendDomains` wrappers in `domains.public.ts` only. Workspace `/api/v1/domains` is unchanged. |
| `src/core/auth/permissions.ts` (+ `permissions.test.ts`) | **Rev. 3 (N4):** new `StaffPermissionAction` `"ip_pools.transfer_dedicated"`, added to `ALL_STAFF_ACTIONS` only. `super_admin` gets it, `deliverability` does not. |
| `src/modules/send/emails/email.repository.ts` (additional, Rev. 3) | `finalizeClaimedMessageWithEvent` status union gains `"cancelled"` (no event). `findQueuedMessagesForDomainPage(tenantId, domainId, cursor, limit)` and `cancelQueuedMessageFenced(id, tenantId, createdAt)` (`WHERE status = 'queued'`) for the N5-B expiry sweep. |
| `prisma/schema/domains.prisma` | **D14, N5-A confirmed:** `sendBlocklistedAt DateTime? @map("send_blocklisted_at") @db.DateTime(3)`. |
| `src/modules/send/send.events.ts` | Critical listeners: `send.ip_address_changed` → enqueue `send-ip-sync`; `send.blocklist_listed` → staff alert emails. |
| `src/modules/send/index.ts` | Export `adminIpPoolRoutes`, job processors, and constants. |
| `src/apps/api.ts` | `staffRouter.use("/send", adminIpPoolRoutes)` (after `requireStaff`). |
| `src/apps/worker.ts` | Pass `token` to `processSendDeliveryJob`. Dispatch `send-ip-warmup`, `send-blocklist-check` and `send-queued-age-scan` (maintenance), and `send-ip-sync` (provisioning). |
| `src/modules/identity/identity.public.ts` | `findActiveStaffByRoles(roles): Promise<Array<{ id, email }>>`. **Rev. 4:** `findActiveTenantOwnerContact(tenantId): Promise<{ id, email, phone, locale } \| null>` (owner, `status = 'active'`). |
| `src/modules/domains/domains/domains.public.ts` (+ `domains/index.ts` export) | `listDomainsForBlocklist(afterId, limit): Promise<Array<{ id, tenantId, name, sendBlocklistedAt }>>`. Keyset by id over `purpose IN ('send','both')`. Returns domains that are sendable **with the block flag ignored**, plus every currently blocked domain (F-22). **Rev. 2:** `evaluateSendable` adds `sendBlocklistedAt === null`, and `findDomainByNameForTenant` returns `sendBlocklisted`. `lockDomainForBlocklistInTx(tx, domainId)` (`FOR UPDATE`, L1) and `setDomainSendBlocklistedInTx(tx, domainId, at \| null)` are the only writers of the column (domains-owned boundary). |
| `tests/setup/send-integration-helpers.ts` (+ its test) | Seed a usable `send_trial` IP for the real-DB send suites (F-12). Seeding stays behind the existing local-DB guard. |
| `AGENT/project-context/*`, `AGENT/api/testing/api-inventory.md`, `docs/postman/Mail-Real all team.postman.json` | Docs (§13). |

---

## 6. Integrations and Dependencies

- **Import direction (no new cycles; `npm run check:circular` must stay at 0):**
  - `send/ip-pools` → `platform` (`getSetting`, `notify`)
  - `send/ip-pools` → `identity` (`auditService`, `findActiveStaffByRoles`)
  - `send/ip-pools` → `domains` (`listDomainsForBlocklist`)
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
`send_messages` (`ip_id` already exists, still a plain column) and `send_accounts`. `domains` gets one nullable column (§7.4; Rev. 2).

### 7.4 Rev. 2 schema additions (each pending the noted question)
| Change | Why | Question |
|---|---|---|
| **Rev. 4:** table `send_message_alerts` (`message_id CHAR(36) NOT NULL`, `alert_type ENUM('queued_24h','capacity_never_fit') NOT NULL`, `first_alerted_at DATETIME(3) NOT NULL`, `last_alerted_at DATETIME(3) NOT NULL`, `alert_count INT UNSIGNED NOT NULL DEFAULT 1`, `PRIMARY KEY (message_id, alert_type)`, `CHECK (last_alerted_at >= first_alerted_at)`, `CHECK (alert_count >= 1)`). **No FK**, because `send_messages` is a partitioned table, and MySQL allows no FK on or referencing partitioned tables (same rule as `send_events`). Integrity is guaranteed by the application through the insert-time parent lock and same-transaction retention deletion (§3.4-L). No ledger-specific retention period. Lives in the main IP-pools migration. | Durable, crash-safe alert dedupe for N3 (once per message) and O-1 (24 h recurrence). The decision commits with the outbox event (§3.4-N3, §3.4-O1). Not in the Schema Lessons: an ops ledger needed to meet the user's durable-dedupe requirement. | Rev. 4 user requirement (durable dedupe preferred) |
| **N5-A confirmed (Rev. 3).** `domains.send_blocklisted_at DATETIME(3) NULL`, added INSTANT in its own migration. No index needed, because it is read through the PK and the existing domain lookups. The blocklist lister pages by id. | D14. The existing status model cannot hold the state (F-19). Nullable, so no backfill; existing rows mean "not blocked". | N5-a |
| `ip_addresses.configuration_version BIGINT UNSIGNED NOT NULL DEFAULT 1` and `confirmed_configuration_version BIGINT UNSIGNED NOT NULL DEFAULT 0`, plus `CHECK (confirmed_configuration_version <= configuration_version)` and `CHECK (configuration_version >= 1)`. The `BIGINT UNSIGNED` type matches `domain_routing_state.version`. | D15 readiness gate: not selectable before the MTA confirms (§3.4-N6). | **N6 confirmed (Rev. 3)** |

~~Send-owned table alternative~~ (rejected by N5-A, Rev. 3).

---

## 8. API Endpoints and Validation

All routes are mounted at `/admin/v1/send` on `staffRouter`, after router-level `requireStaff`. Each route also declares `requireStaff` and `requireStaffCan(...)` explicitly, matching `refund.routes.ts` and `admin.routes.ts`. The auth header is `Authorization: Bearer <staff access token>`, and the response envelope is `res.status(..).json({ data })` per the convention.

| Method | Path | Permission | Validation (`.strict()`) | Purpose / audit action |
|---|---|---|---|---|
| GET | `/admin/v1/send/ip-pools` | `deliverability.monitor` | Query: `kind?` (enum), `limit` 1..100 (default 20), `cursor?` | List pools with `ipCount` per status. |
| POST | `/admin/v1/send/ip-pools` | `ip_pools.manage` | Body: `{ kind: "dedicated", tenantId: uuid, name: string 1..100 trimmed }` | Create a dedicated pool. Rejections: tenant without a Send account → 404 `SEND_ACCOUNT_NOT_FOUND`; tier ≠ enterprise → 409 `DEDICATED_IP_REQUIRES_ENTERPRISE`; existing pool → 409 `DEDICATED_POOL_EXISTS`. Audit `staff.send_ip_pool_created` (tenantId = pool tenant). Returns 201. |
| POST | `/admin/v1/send/ip-pools/:poolId/ip-addresses` | `ip_pools.manage` | Params: `{ poolId: uuid }`. Body: `{ address: string }` (IPv4/IPv6 via `net.isIP`, canonicalized; private, loopback, link-local, and reserved ranges are rejected as `VALIDATION_FAILED`). | Add an IP: `warming`, day 0, `daily_cap = schedule[0]`. Duplicate → 409 `IP_ADDRESS_TAKEN`. Unknown pool → 404 `IP_POOL_NOT_FOUND`. Audit `staff.send_ip_added`. Outbox `send.ip_address_changed`. Returns 201. |
| GET | `/admin/v1/send/ip-addresses` | `deliverability.monitor` | Query: `poolId?` uuid, `status?` enum, `limit`, `cursor?` | Screens 11.5/11.7. Each item: `{ id, address, pool: { id, kind, name, tenantId }, status, blocklisted, warmupDay, warmupTotalDays, dailyCap, todayCount, lastBlocklist: { checkedAt, listed, lists: [{ listName, listed, checkedAt }] } \| null }`. `todayCount` comes from Redis `MGET`. If Redis is unavailable, `null` with no failure. |
| PATCH | `/admin/v1/send/ip-addresses/:id` | `ip_pools.manage`. **Rev. 3 (N4):** a move whose source **or** target pool is dedicated additionally needs `ip_pools.transfer_dedicated` (`super_admin` only; O-2 resolved), checked in the service against the locked pool rows → 403 `FORBIDDEN`. The service also re-asserts `ip_pools.manage` (defense in depth). | Params: `{ id: uuid }`. Body: `{ action?: "pause"\|"resume"\|"retire", poolId?: uuid, reason?: string 1..500 }`. At least one of `action`/`poolId` (`.refine`). **`reason` is required when `poolId` is present** (Rev. 2, D11). `action` and `poolId` together are rejected, because a move requires a paused IP and a resume happens afterwards. | D11 transitions and moves. Errors:<br>• invalid transition → 409 `IP_STATUS_TRANSITION_INVALID`<br>• retired → 409 `IP_ADDRESS_RETIRED`<br>• unknown IP → 404 `IP_ADDRESS_NOT_FOUND`<br>• same pool → 409 `IP_POOL_UNCHANGED`<br>• **move while not paused → 409 `IP_MOVE_REQUIRES_PAUSED`**<br>• **in-flight messages → 409 `IP_ADDRESS_IN_FLIGHT`**<br>• dedicated target whose tenant is not enterprise → 409 `DEDICATED_IP_REQUIRES_ENTERPRISE`<br>Audits `staff.send_ip_status_changed` / `staff.send_ip_moved` with full before/after, one row per affected tenant (D11). Bumps `configuration_version`. Outbox `send.ip_address_changed`. |

- Errors common to all routes: 401 `UNAUTHORIZED` (no or invalid token), 403 `FORBIDDEN` (customer token, `support`/`finance`/`sales` staff, or a disabled staff user), 403 `STAFF_PASSWORD_CHANGE_REQUIRED`, 422 `VALIDATION_FAILED` (including unknown fields).
- `GET /ip-addresses` items also include `mtaReady: boolean` (`confirmed_configuration_version = configuration_version`, N6) so staff can see an IP that is waiting on sync.
- **Customer-facing change (D14; N5-D confirmed in Rev. 3):**
  - `POST /v1/emails`, `POST /v1/emails/batch` and the dashboard send paths return `403 SEND_DOMAIN_BLOCKLISTED` for a blocked sending domain.
  - The Send domain responses gain a read-only `sendBlocklisted` field.
  - These endpoints will be documented in the API docs and Postman.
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
- **Audit (FR-ADM-02):** every staff mutation writes `audit_log` in the same transaction. System blocklist flips for IPs and domains are audited with `actor.kind = "system"` (D17; verified F-21).
- **Cross-tenant safety (D11):**
  - Tenancy of an IP is derived only from its current pool.
  - Selection and the fenced assignment re-check the pool, so an IP moved away from tenant A can never carry A's mail again.
  - Moves require a paused IP, no in-flight messages, and the MTA re-sync before a resume.
  - Per-tenant audit rows prevent one tenant's audit from revealing the other tenant's identity. Each row carries only its own tenant id. The other side appears as a pool id and kind, not a tenant id.
- **Alerts:** pool-exhaustion and queued-age alerts go to staff and ops sinks only. Tenant ids appear only for dedicated pools and are never sent to customers (D9-D).
- **Domain block:** written only by the system job through the domains public boundary, and never from customer input.

---

## 10. Concurrency, Invariants, Locking, Constraints, Retries

### 10.1 Lock order
None of the IP tables are part of L1–L8. The local order is **`send_accounts` → `ip_pools` → `ip_addresses` (ascending id)**, plus the `system_locks` marker first in the warm-up transaction.
- **Rev. 2:** the domain-block transaction locks exactly one `domains` row (**L1**) with `FOR UPDATE` and nothing else. It only inserts into `blocklist_checks`, `audit_log` and `outbox_events`, so the L1→L8 order is respected.
- No transaction mixes a domain lock with IP locks: IP targets and domain targets are processed in separate transactions.

| Operation | Invariant | Race | Protection |
|---|---|---|---|
| Create dedicated pool | Only enterprise; ≤1 per tenant | Concurrent creates; a concurrent tier change | One transaction: `SELECT tier FROM send_accounts WHERE tenant_id=? FOR SHARE` → validate → INSERT → audit. `UNIQUE(tenant_id)` makes the loser get 409 (P2002 mapped). The CHECK enforces kind/tenant. |
| Add IP | Unique address; valid initial state | Concurrent adds of the same address | `UNIQUE(address)` gives 409. Pool row `FOR SHARE` (exists, and enterprise re-checked for dedicated). `daily_cap > 0` CHECK (schedule validated first). |
| PATCH IP | Valid transition; move target exists | PATCH vs PATCH; PATCH vs warm-up; PATCH vs blocklist flip | One transaction: target pool `FOR SHARE` (if moving) → `ip_addresses FOR UPDATE` → validate the transition on the locked row → UPDATE → audit → outbox. |
| Warm-up | Exactly one step per IP per UTC day; never steps a blocklisted or non-warming IP | Two runs on the same day; concurrent PATCH or blocklist flip | `withSendSystemLock("send_ip_warmup")`. Inside one transaction: `INSERT IGNORE system_locks('send_ip_warmup:<day>')` (0 rows → return) → `SELECT … WHERE status='warming' AND blocklisted=0 ORDER BY id FOR UPDATE` → per-row UPDATE using the locked values. A crash rolls back the marker too. A paused, retired, or blocklisted IP is re-checked under the lock. |
| **IP daily cap** (core invariant, FR-DLV-08) | `count(ip, day) ≤ daily_cap` always | Many workers at once (concurrency 5 × N processes) | One Lua script runs atomically in Redis (§10.2): check, `INCRBY`, and rollback in a single evaluation, so no interleaving is possible. The cap passed in is read from MySQL at pick time. If a cap shrinks mid-day (not possible today; there is no cap-edit endpoint), the stricter value still wins at the next pick. |
| **Per-message reservation** (Rev. 2, D3) | One message counts at most once per IP per day | Retry, re-claim, delayed replay or crash on the same day | Reservation hash `res:<messageId>` inside the same atomic `reserve` script. Reuse without increment. A switch refunds a not-submitted reservation in the same script. `markSubmitted` runs before submit. Only the claim owner calls these (fenced `ip_id` write). |
| **Domain block flag** (Rev. 2, D14) | Blocked while any provider is listed or inconclusive; cleared only when all are clean; one transition per change | Overlapping runs; DNS loop writing `status` concurrently | Short transaction with `domains FOR UPDATE` (L1). The new state is computed from this run's conclusive results plus the locked current flag. Write and audit happen only if the value changes. The column is separate from `status`, so DNS-loop writes never conflict logically. Row-level lock waits are short. |
| **IP move** (Rev. 2, D11) | Old tenant can never send from the IP after the move | In-flight claim picked the IP before the move | Preconditions inside the transaction: `ip FOR UPDATE`, `status = paused`, and `hasInFlightForIp = false`. A message claimed but not yet assigned cannot get this IP, because the fenced assign `JOIN` requires the expected pool, an eligible status and matching versions. |
| Worker `ip_id` write | Written only by the current claim owner | Stale worker after the lease expired | `UPDATE … WHERE status='sending' AND claim_token=?`. If 0 rows, refund the reservation and stop (ownership lost). |
| Blocklist flip | `blocklisted` reflects the latest conclusive results; one alert per new listing | Overlapping runs; a run vs a PATCH | A Redis lease `SET send:lock:blocklist-check NX PX=<budget>` keeps one runner. DNS runs **outside** transactions. Per IP: one short transaction does `SELECT ip FOR UPDATE` → read the latest row per list (`ORDER BY id DESC LIMIT 1` per list) → INSERT rows → compute → UPDATE `blocklisted` → audit → outbox `send.blocklist_listed` with `previousCheckId`. Domains: the same, without a row lock. Alert dedupe key `bl:{type}:{targetId}:{list}:{previousCheckId\|none}:{staffId}`, so even overlapping runs that read the same previous row send one email. |
| MailServer sync (Rev. 3, N6) | An IP is ready only for the exact version the MTA confirmed | Out-of-order, duplicate, delayed or failed sync jobs; a newer change during a sync | Server-side version compare-and-set (`setSendingIp` returns `stale` for an older version). DB compare-and-set `confirmed_configuration_version = v WHERE configuration_version = v AND confirmed_configuration_version < v`. A bump in the change transaction makes the IP unready at once. The reconcile sweep re-enqueues lost syncs. |
| Blocked-domain expiry vs worker (Rev. 3, N5-B) | A cancelled message is never submitted, and a submitting message is never double-handled | Sweep vs worker claim; a late delayed job; a clear vs the sweep | The sweep updates only `status = 'queued'` rows (fenced). The worker claims only `queued` rows. The worker's own cancel is claim-fenced. The sweep re-reads the block under the domain row's `FOR SHARE` before each batch. A pre-submit block re-check narrows the in-flight window. |
| Owner notification (Rev. 3, N5-D) | One notification per block transition | Outbox redelivery; repeated hourly observations | The event is written only on the NULL→set transition, inside the transition transaction. The dedupe key includes `transitionCheckId`. |
| Long-queued alert (N3; Rev. 4/5 durable) | One alert record per message per continuous condition, and no orphan rows | Hourly scans, Redis loss, crash between decision and emission, overlapping runs, a race with retention | Single runner (`withSendSystemLock`). Per candidate: message `FOR SHARE` (non-terminal) then `INSERT IGNORE` into the ledger primary key, plus `outbox.add`, in **one transaction**. Emission happens only through the committed outbox event (at-least-once). No other long-queued alert exists. |
| Never-fit alert (O-1; Rev. 5 sequence) | At most one critical alert per message per 24 h while the condition lasts. No lost decisions | Worker rechecks every 300 s; duplicate or stalled jobs; lease takeover; crashes | One transaction **while the claim is owned**: message `FOR UPDATE` plus a claim-token fence → ledger `FOR UPDATE` → interval-gated insert or update → outbox → fenced release to `queued` → commit. `moveToDelayed` happens only after commit, when no claim is held. Reset is a same-transaction ledger delete with the fenced `ip_id` assignment. |
| Ledger vs retention (Rev. 5) | No orphan ledger rows | An alert write racing message deletion | Both serialize on the `send_messages` row lock (write: `FOR SHARE`/`FOR UPDATE` with an existence or status check; retention: batch `FOR UPDATE`, then ledger delete before message delete in one transaction). |

### 10.2 Capacity Lua (sketch). Rev. 2: superseded in detail by the reservation model in §3.2 D3. The candidate ordering and refund rules below still apply.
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

### 10.4 Durable recovery beyond 31 days and long-queued monitoring (Rev. 2, D9-B/E)
- **Job:** `send-queued-age-scan`, hourly at `:50`, single-runner via `withSendSystemLock("send_queued_age_scan")`. Like `reconcileSendDelivery`, it makes only BullMQ and Redis calls in the lock scope, and no HTTP or DNS calls.
- **Query:** `SELECT … FROM send_messages WHERE status IN ('queued','sending') AND created_at < NOW() - INTERVAL 31 DAY [keyset (created_at, id)] LIMIT 200`.
  - No lower bound, using the existing `send_messages_status_created_at_idx (status, created_at, id)`. It probes each partition's local index.
  - Every row is visited because a recovered message stays in place until it is delivered.
- **Per row it reuses the extracted Pass 1 and Pass 2 handlers**, so behaviour is identical to the in-window reconciler:
  - `queued` with a missing BullMQ job → re-add the job.
  - `queued` with a `failed` job → mark the message failed.
  - `sending` with an expired claim → probe, then finalize, mark failed, or release and re-add.
- **Monitoring (Rev. 5, F1: one N3 behaviour only):**
  - The **only** long-queued alert is the durable per-message N3 alert in §3.4-N3. The scan runs the §3.4-N3 ledger transaction for queued messages older than `send.queued_age_alert_hours`, and alerts only for messages without a `queued_24h` row.
  - There is **no** daily, hourly or Redis-deduplicated count alert. The Rev. 2–4 "one alert per day (Redis dedupe)" behaviour is **removed**.
  - `countQueuedOlderThan(send.queued_age_alert_hours)` is kept as a **log metric only** (`olderThanThreshold`), with no alert.
  - The per-pool breakdown in the N3 alert payload comes from the best-effort `send:ipwait:*` markers.
  - The run logs `{ recovered, finalized, olderThanThreshold, newQueuedAlerts }`.
- **Wall budget:** 45 s, like the reconciler. Remaining rows are handled on the next run.
- **Result:** no message older than 31 days can stay orphaned for more than about 1 h after a Redis loss or a crash. With this scan in place, unbounded waiting is safe (D9-E).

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
- **Rev. 2:**
  - `IP_MOVE_REQUIRES_PAUSED` (409)
  - `IP_ADDRESS_IN_FLIGHT` (409)
  - `SEND_DOMAIN_BLOCKLISTED` (403, customer-facing, N5-D confirmed)

Reused: `SEND_ACCOUNT_NOT_FOUND`, `CONFIGURATION_ERROR`, `VALIDATION_FAILED`, `FORBIDDEN`, `UNAUTHORIZED`.

### 11.2 Jobs
| Job | Queue | Trigger | Behaviour |
|---|---|---|---|
| `send-ip-warmup` | maintenance | `5 0 * * *` | D10. Logs `{ stepped, activated, skippedAlreadyRan }`. A malformed schedule fails closed with an error log plus alert, and nothing is changed. |
| `send-blocklist-check` | maintenance | `35 * * * *` (D4) | Redis lease. IPs (non-retired) first, then domains (keyset pages of 200). DNS concurrency is bounded (10) within a wall budget (20 min). Answers are interpreted per D5. Inconclusive results write no row and raise a deduplicated alert. |
| `send-ip-sync` | provisioning | outbox `send.ip_address_changed` | D15 |
| `deliver-email` (changed) | send-delivery | existing | Step 3c IP choice with the reservation (D3/N2). D9 wait, warm-up-aware (N1). Never-fit: stays queued, plus a ledger-controlled alert (O-1). Blocked-domain wait or cancel (N5-B, including the O-4 rule). `sourceIp` on submit. |
| `send-ip-sync-reconcile` (Rev. 3) | maintenance | `*/10 * * * *` | Re-enqueue `send-ip-sync` for non-retired IPs where `confirmed_configuration_version < configuration_version` (N6). |
| `send-queued-age-scan` (Rev. 2) | maintenance | `50 * * * *` | §10.4 |

### 11.3 Logging and alerts
- pino events: `send_ip_selected` (ids only), `send_ip_capacity_wait`, `send_ip_pool_exhausted`, `send_ip_warmup_step`, `send_blocklist_listed`, `send_blocklist_delisted`, `send_dnsbl_inconclusive`.
- `alertSink.sendAlert` fires for `send_ip_blocklisted`/`send_domain_blocklisted` (critical), `send_ip_pool_exhausted` (warning, deduped hourly via Redis `SET NX EX 3600`), and `send_dnsbl_misconfigured`.
- **Rev. 2 alerts:**
  - `send_dnsbl_inconclusive` (hourly dedupe)
  - `send_messages_queued_too_long` (warning; **once per message per continuous condition**, durable ledger, N3/F1; the only long-queued alert, with no daily aggregate, Rev. 5)
  - `send_message_exceeds_ip_capacity` (critical; O-1 resolved; at most once per message per 24 h while never-fit, durable ledger; the message stays `queued`)
  - `send_domain_delisted` / `send_ip_delisted` (info)
- No message bodies or recipients are logged.

---

## 12. Automated Testing Strategy (mocked Prisma and Redis; Jest)

The task-mandated tests are marked ★.

**DNS and MailServer adapters:**
- T-A1: `FixtureDnsResolver.resolveA` with found, not_found, per-resolver disagreement, and errors.
- T-A2: the public resolver's `resolveA` maps ENOTFOUND/ENODATA to `not_found` (mocked `Resolver`).
- T-A3: `FakeMailServer.setSendingIp` is idempotent and records `sourceIp`.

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

**Rev. 2 additions:**
- **D1:** T-D2b. A dedicated tenant whose IPs are all paused, blocklisted or not ready delays (`NONE`) and **never** picks a shared IP, even with shared capacity available.
- **D3 reservations** (in-memory Redis stub implementing the script logic, plus a real-Redis variant in the gate):
  - T-D9: the same message on the same day across 3 attempts counts once.
  - T-D10: delayed-job replay and a re-claim after a simulated crash reuse the reservation.
  - T-D11: 20 concurrent messages against cap 5 → exactly 5 reserved, 15 delayed.
  - T-D12: switching a not-submitted reservation refunds the old IP. Switching a submitted one (unknown outcome) keeps it (N2).
  - **T-D13 (Rev. 4):** a never-fit message stays `queued` (never `failed` or `cancelled`) and raises the controlled critical alert (details in T-O1a…f).
  - T-D14: temporary misfit → delayed to midnight.
  - T-D15 (Rev. 4): a schedule that is decreasing, or whose **last** value is < 150 → `CONFIGURATION_ERROR` (the warm-up job does nothing, the worker fails closed).
- **D5 (`dnsbl.providers.test.ts`):**
  - T-B10: per-provider codes (ZEN, Barracuda, DBL; unknown code → error).
  - T-B11: listed on resolver 1 and timeout on resolver 2 → listed.
  - T-B12: NXDOMAIN on resolver 1 and timeout on resolver 2 → **inconclusive**, no row, flag unchanged.
  - T-B13: all resolvers NXDOMAIN → clean row.
- **D14 domains:**
  - T-B14: a listed domain sets `send_blocklisted_at`, writes a system audit, and sends one alert. The next hourly "still listed" run gives no transition and no alert. An inconclusive result keeps it blocked. All clean → cleared, while `status` and `verified_at` stay untouched.
  - T-B15: `evaluateSendable` returns false when blocked. `POST /v1/emails` → 403 `SEND_DOMAIN_BLOCKLISTED`. A verified-then-degraded domain stays non-sendable after the block is cleared if DNS is still broken.
  - T-B16: a blocked domain is still listed for checks (F-22).
  - T-B17: queued messages of a blocked domain wait, not fail (N5-B, under 24 h).
- **D9 (`queued-age-scan.service.test.ts`):**
  - T-Q1: a queued message 40 days old with a missing job is re-enqueued.
  - T-Q2: an expired `sending` claim 40 days old is recovered.
  - T-Q3: a `delayed` job is skipped, never re-added.
  - T-Q4 (Rev. 5): the scan raises **no** count-based or daily alert. With 3 messages older than 24 h it emits one N3 outbox event covering exactly those 3, and on the next two runs (including one after a UTC day change) it emits nothing new. `olderThanThreshold` is logged each run.
  - T-Q5: the pool-exhaustion alert contains `tenantId` only for dedicated pools.
  - T-Q6: Pass 1 behaviour is unchanged (regression, using the extracted helper).
- **D11:**
  - T-P8: a move requires paused (409).
  - T-P9: in-flight → 409.
  - T-P10: a cross-tenant move writes two audit rows with full before/after and bumps `configuration_version`.
  - T-P11: after a move, an old-tenant message cannot get the IP (fenced assign returns 0 → refund).
  - T-P12: `reason` is required with `poolId`.
- **D15:**
  - T-S1: an IP with `confirmed_configuration_version < configuration_version` is never selected.
  - T-S2: a stale sync completion (version mismatch) does not mark it ready.
  - T-S3: a sync failure is retried and the IP stays not ready.
- **D7:** seed test asserts `dedicated_ip.isActive = false`. Checkout of `dedicated_ip` → 422 `ADDON_NOT_AVAILABLE`.

**Rev. 3 required race-condition and failure-path tests (N1–N6):**
- **N1 capacity becomes sufficient while queued:**
  - T-N1a: a message with n = 150 on a pool whose only IP is warming at cap 100 → `NOT_FIT` wait. The warm-up step moves the cap to 150 → the next evaluation reserves and sends.
  - T-N1b: a `NOT_FIT` message woken before today's warm-up marker exists → delayed 300 s, not to the next midnight, so no day is lost.
  - T-N1c: `FULL` → delayed to the next UTC midnight, and reserves after the counter rolls over.
  - T-N1d: no BullMQ attempt is consumed across 10 waits (`attemptsMade` unchanged).
  - T-N1e: schedule validation rejects decreasing schedules and a last value < 150. It accepts equal consecutive values (non-decreasing).
  - T-N1f (Rev. 4): the warm-up timing race. A `NOT_FIT` message wakes at 00:01. The marker is missing → it waits 300 s. The warm-up commits at 00:05. The 00:06 re-evaluation reserves.
  - T-N1g (Rev. 4): normal waiting over 3 warm-up days (caps 50 → 100 → 150) for n = 150 → sent on day 3, never `failed`.
- **N2 reservations:**
  - T-N2a: a same-IP retry on the same day (3 attempts, a crash, a delayed replay) → counter +n exactly once.
  - T-N2b: an unknown outcome on IP-A, then IP-A paused, then a retry → the probe returns `unknown` → reserves on IP-B. IP-A keeps n, IP-B gets +n. No refund of IP-A.
  - T-N2c: an unknown outcome where the probe returns `accepted` → finalized `sent`, no second reservation.
  - T-N2d: a not-submitted reservation switched to another IP → the old IP is refunded in the same script.
  - T-N2e: two workers race on the same message (duplicate job) → only the claim owner reserves.
- **N3 long-queued alert:**
  - T-N3a: queued 23 h → no alert. 24 h 10 min → alert on the next hourly scan.
  - T-N3b: the same message is still queued on the following 5 scans → no new alert.
  - T-N3c: a future-scheduled message is measured from `scheduled_at`.
  - T-N3d: a new long-queued message joins while an old one is still queued → the alert covers only the new one.
  - T-N3e (Rev. 4): Redis is flushed between scans → **no** repeat alert (durable ledger).
  - T-N3f: a crash after the ledger `INSERT` but before commit (simulated rollback) → no ledger row and no outbox event. The next scan alerts exactly once.
  - T-N3g: outbox redelivery after a listener failure → the alert sink is called again (at-least-once emission) but **no** new ledger row. Asserts the emission-vs-creation distinction.
  - T-N3h: a message scanned across a UTC day boundary while still queued → no new alert (no daily re-alert). The message is sent, then retention purges it → its ledger row is deleted in the same batch.
- **O-1 never-fit (Rev. 4):**
  - T-O1a: a schedule invariant broken (an active IP's `daily_cap` edited below n) → `reserve` returns `NEVER_FIT`, the message stays `queued`, `moveToDelayed(+300 s)`, no attempt is consumed, and one critical alert with `{ messageId, poolId, recipientCount, ceiling }` and no content.
  - T-O1b: rechecks every 300 s for 23 h → no further alerts.
  - T-O1c: a recheck after 24 h → exactly one more alert (`alert_count = 2`).
  - T-O1d (Rev. 5): the invariant is restored → the reservation succeeds. The fenced `ip_id` assignment and the `capacity_never_fit` delete commit in one transaction, and the `queued_24h` row is untouched. A later never-fit for the same message → alerts immediately. Works even when the BullMQ job data or Redis was lost (no flag dependency).
  - T-O1e: never auto-`failed` or `cancelled` across 100 rechecks.
  - T-O1f: two duplicate jobs for the same message → only the claim owner reaches the decision transaction, which gives a single alert decision. The second run claims after the release and is suppressed by the ledger interval.
  - T-O1g (Rev. 5): ownership lost before the decision (claim token changed by lease expiry plus reconciler) → the step-2a fence fails, everything rolls back, and there is no ledger write, no outbox event and no release by the stale worker.
  - T-O1h: an error injected between the outbox write and the release → full rollback (no ledger change, no event). After the lease expires, the next evaluation makes the decision exactly once.
  - T-O1i: a crash after commit, before `moveToDelayed` → the message is `queued`. The stalled job re-runs, re-claims, and the ledger row suppresses a duplicate alert.
  - T-O1j: assert ordering: `moveToDelayed` is called only after the transaction commits, and never while the claim is held.
- **`send_message_alerts` integrity (Rev. 5):**
  - T-L1: retention batch → the ledger rows (both types) are deleted in the same transaction as their messages, and before them. A rollback injected after the ledger delete leaves the messages and the ledger rows intact.
  - T-L2: an N3 insert racing retention for a message that just became terminal → the `FOR SHARE` existence check finds no non-terminal row, so no ledger row is written.
  - T-L3: soft-deleted (`cancelled`) and other terminal messages keep their ledger rows until retention, and no further N3 or O-1 decisions are made for them.
  - T-L4: the O-1 reset deletes only `capacity_never_fit`. N3 inserts only `queued_24h`. A message holding both rows keeps independent lifecycles.
  - T-L5: no `send_message_alerts` row exists whose `message_id` is missing from `send_messages` after a mixed retention, cancel and alert run (an orphan sweep assertion in the real-DB gate suite).
- **N4 transfers:**
  - T-N4a: `deliverability` moving dedicated A → dedicated B → 403, nothing written.
  - T-N4b: `super_admin` with the IP not paused → 409 `IP_MOVE_REQUIRES_PAUSED`.
  - T-N4c: an in-flight `sending` message on the IP → 409 `IP_ADDRESS_IN_FLIGHT`.
  - T-N4d: target tenant not enterprise → 409.
  - T-N4e: missing `reason` → 422.
  - T-N4f: success → `warmup_day`, `daily_cap` and the Redis counter are unchanged; `configuration_version` is incremented; two audit rows (A and B) with full before/after.
  - T-N4g: after the move, an A message's reservation on that IP is rejected and the fenced assignment gives 0 rows.
  - **N4 authorization matrix (Rev. 4, O-2 resolved). Every case runs through the route (supertest) and through a direct service call:**
    - T-N4-M1: dedicated → dedicated: `super_admin` 200; `deliverability` 403.
    - T-N4-M2: dedicated → shared: `super_admin` 200; `deliverability` 403.
    - T-N4-M3: shared → dedicated: `super_admin` 200; `deliverability` 403.
    - T-N4-M4: shared → shared: `deliverability` 200 (with all D11 preconditions met); `super_admin` 200.
    - T-N4-M5: `support`, `finance`, `sales` → 403 at the route for all four cases.
    - T-N4-M6: a customer token → 403.
    - T-N4-M7: no token → 401.
    - T-N4-M8: a **direct service call** with a `deliverability` ctx for D→S → 403 with nothing written (no bypass outside the route).
    - T-N4-M9: the pool kind comes from the locked rows. A tampered request cannot downgrade the check.
    - T-N4-M10: `permissions.test.ts`: only `super_admin` has `ip_pools.transfer_dedicated`.
    - Each allowed case also asserts the D11 safeguards (paused, no in-flight, valid target, `reason`) and the per-tenant audit rows.
- **N5 domain block:**
  - T-N5a: the domain is blocked while messages are queued → the worker releases and delays 1 h, no submit.
  - T-N5b: the domain is blocked between a worker's claim and its submit → the pre-submit re-check refunds the reservation and waits.
  - T-N5c: 24 h expiry → every queued message of the domain becomes `cancelled`, payloads are deleted, jobs removed, and one system audit row is written.
  - T-N5d: the expiry sweep and a worker race on the same message → exactly one of them wins (the sweep's fenced update affects 0 rows on a `sending` row; the worker cancels through the claim-fenced finalize). Never submitted.
  - T-N5e: a late-firing delayed job after the cancel → the claim affects 0 rows, no submit.
  - T-N5f: block ≥ 24 h seen by the worker preflight → claim-fenced `cancelled`.
  - T-N5g: a clear lands just before the sweep batch → the sweep skips the domain.
  - T-N5h: unblock → a waiting message is re-evaluated at its next hourly recheck through the full preflight (still requires SPF/DKIM `ok` and sendable `status`). `status` and `verified_at` are never modified.
  - T-N5i: an owner with an email → exactly one `email` plus one `in_app` notification row on the transition. **No `sms`.** Five later hourly "still listed" runs → no new rows.
  - T-N5j: outbox redelivery of the same event → the per-channel dedupe keys give no new rows. Clear followed by a new listing → one new email plus one in-app (new `transitionCheckId`).
  - T-N5m (Rev. 4): owner with `email = null` and a phone → `sms` plus `in_app`, no email. Owner with neither → only `in_app`, and a log line.
  - T-N5n: an owner whose status is not `active`, or no owner at all → no notification, `send_domain_block_owner_unavailable` is logged, the event is acknowledged without a retry loop, and the staff alert still fires.
  - T-N5o: email delivery fails at the provider → the notification job retries and ends `failed`. **No** SMS fallback is attempted.
  - T-N5p: admins of the tenant receive nothing (owner-only scope).
  - **O-4 / F5 (Rev. 4):**
    - T-N5q: a due queued message is cancelled at the 24 h threshold.
    - T-N5r: a **future-scheduled** queued message (`scheduled_at = now + 3 d`) is also cancelled at the same threshold, its delayed BullMQ job removed and its payload deleted.
    - T-N5s: a domain unblocked at 23 h → the sweep cancels nothing, and the messages proceed through normal eligibility.
    - T-N5t: a worker claim racing the sweep → the message is either cancelled or handled by the worker's claim-fenced path, never submitted after cancellation.
    - T-N5u: a late-firing BullMQ job (removal failed) for a cancelled future-scheduled message → the claim affects 0 rows, no submit, no reservation.
    - T-N5v: soft delete → the row stays `cancelled` and is readable via `GET /v1/emails/:id`; retention later purges the row and its ledger rows.
  - T-N5k: Workspace domain flows (`mail.jobs.ts` sending state) are unaffected by the block.
  - T-N5l: `GET` on the Send domain shows `sendBlocklisted: true`. Workspace `GET /api/v1/domains/:id` has no such field.
- **N6 confirmations:**
  - T-N6a: a new IP is not selectable until the sync confirms version 1.
  - T-N6b: change v1 → v2 while the v1 sync is in flight → the v1 sync returns `applied` but the DB compare-and-set fails (configuration is now 2), so the IP is not ready.
  - T-N6c: the v1 job arrives after the v2 job → the server returns `stale`, and v1 is never confirmed.
  - T-N6d: `stale`, and `getSendingIp` returns the current version → confirmed.
  - T-N6e: a sync error → retried, and the IP stays unready.
  - T-N6f: a lost job → `send-ip-sync-reconcile` re-enqueues it.
  - T-N6g: a fake-adapter contract test (versioned compare-and-set, equal-version idempotence).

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
- `AGENT/project-context/`: BACKGROUND_JOBS_AND_EVENTS (3 jobs and 2 events), MODULE_DEPENDENCIES (new boundaries), DATABASE_ARCHITECTURE (3 tables), EXTERNAL_INTEGRATIONS (`resolveA`, `setSendingIp`, `sourceIp`, DNSBL resolver), CONFIGURATION_REFERENCE (6 settings), KNOWN_LIMITATIONS_AND_RISKS (§15), NOTIFICATIONS (2 templates).
- `prisma/README.md` (§5.3).

---

## 14. Implementation Order
1. Integrations: `resolveA` (interface, public, fixture, tests), then `setSendingIp` and `sourceIp` (interface, fake, proxy, tests).
2. Schema: Prisma models, migration SQL, `prisma/README.md`, `tenant-scope.ts`. Run `npx prisma validate` (offline).
3. Errors (codes and messages), events, constants.
4. Public boundary additions: `findActiveStaffByRoles` and `listDomainsForBlocklist`.
5. Repository → service → schemas → controller → routes (staff CRUD), then mount in `api.ts`, then tests.
6. Capacity Lua and the selection service, then the `send.jobs.ts` step 3c and the `assignIpToClaimedMessage` repository method, then the worker token, then tests.
7. Warm-up service and job, schedule, worker dispatch, tests.
8. Blocklist service and job, listeners (alert, sync), `send-ip-sync` job, tests.
9. Seeds (platform settings and templates, catalog add-on) and seed tests. Then the integration helper IP fixture.
9a. **Rev. 2:** domains column and `evaluateSendable` change, the `SEND_DOMAIN_BLOCKLISTED` API mapping and DTO field, then the domain-block flow in the blocklist service.
9b. **Rev. 2:** extract the Pass 1 and Pass 2 handlers (regression tests first), then the durable `send-queued-age-scan` and the long-queued alert.
9c. **Rev. 3:**
   - N6: versioned MailServer methods and the fake, then the columns, the sync compare-and-set, and `send-ip-sync-reconcile`. Done before step 6, because selection depends on readiness.
   - N4: the permission action.
   - N5: worker blocked-domain wait/cancel, the expiry sweep, the owner-notification listener and template.
   - N3: per-message dedupe.
10. Offline checks: `npx prisma validate`, lint, typecheck, `check:circular` (0), `test:unit`, `test:integration` (mocked).
11. Docs, Postman, PR description, report. Final diff review. **Stop. No commit.**

**Deploy-order note for the PR:**
1. `prisma migrate deploy`
2. `prisma generate`
3. Seed the new settings, templates, and add-on
4. **Staff add at least one IP to each mapped pool**
5. Deploy the API and worker. Until step 4 is done, Send messages wait in `queued` (F-12).
6. Configure the DNSBL resolver and licensing (D5).
7. **Rev. 2:** Operations approves `send.warmup_schedule` (D2). The real MTA source-IP capability is confirmed (D15, F-25).

---

## 15. Known Limitations and Residual Risks
- **Real MTA:** sending-IP binding, `setSendingIp`, and `sourceIp` are verified only against `FakeMailServer` (`[REAL-MS]`).
- **DNSBL in production** needs a non-public resolver plus licensing (D5). Until then, results are inconclusive: alerts fire, but no false "listed" or "clean" is ever recorded.
- **Redis-only IP counters (F-18):** a Redis flush or failover without persistence resets that day's counts and could let an IP exceed its warm-up cap for the rest of that day. Mitigation: Redis persistence (AOF), as already assumed by the Send quota and BullMQ.
- **TOCTOU on pause:** a message whose IP was chosen just before a staff pause may still go out on that IP. This affects a single in-flight message and does not violate the cap.
- **`blocklist_checks` growth:** roughly (IPs × 2 + sendable domains × 1) × 24 rows per day. For example, 20 IPs and 1,000 domains give about 25k rows per day, or about 9M per year. A retention follow-up is proposed (D12).
- **Notification templates:** if `send.ip_blocklisted` or `send.domain_blocklisted` is not seeded, `notify()` cannot render. The `alertSink` critical log still fires.
- ~~**Waiting messages:** messages that wait more than 31 days would fall outside the reconciler's partition window.~~ **Rev. 2: resolved** by the durable scan (§10.4).
- **Detection latency (D4):** a new listing is detected up to about 1 h (plus the run's duration) after it happens. Alerts are prompt after detection. Polling is not immediate detection.
- **`blocklist_checks` unbounded growth (D12):** an append-only table with no retention by user decision. A follow-up is required (§16).
- **Over-count after an unknown outcome (D3, N2):** a message may count on two IPs. It never over-sends.
- **Abandoned reservations:** a crash before submit with no same-day retry leaves the units counted until the day ends (conservative under-use).
- **Domain block scope (N5-C confirmed):** Workspace mail is not blocked, so a DBL-listed `both` domain can still send human mail through Workspace IPs. Accepted by the user.
- **Blocked-domain submit window (N5-B):** a submission already past the pre-submit re-check when the block commits may still go out. The window is milliseconds.
- **Expiry timing (N5-B):** the sweep runs hourly, so cancellation happens between 24 h and about 25 h after the block. The worker-side check cancels at ≥ 24 h when it evaluates first.
- **Never-fit (O-1 resolved):** unreachable while schedule validation holds. If it is violated, the message waits indefinitely in `queued` with a critical alert at most every 24 h, until staff fix the configuration or cancel it. This is accepted by the user.
- **Long-queued detection (N3):** up to about 1 h after crossing 24 h. Dedupe is durable (Rev. 4), so Redis loss causes no repeat.
- **Alert and notification emission (Rev. 4):** creation is durable and deduplicated. Emission and external delivery (alert sink, email, SMS) are **at-least-once**: an outbox redelivery after a listener failure, or a crash after the provider accepted a message, can repeat an emission. No exactly-once external delivery is claimed.
- **Ledger integrity depends on a single deletion path (Rev. 5):** `send_message_alerts` has no FK by necessity (partitioned parent). Integrity relies on retention being the only message-deletion path, and on the insert-time parent lock. Any future path that deletes messages must also delete their ledger rows (§3.4-L, §16).
- **Owner reachability (N5-D):** an owner with no email and no phone gets only an in-app notification. There is no cross-channel fallback after a delivery failure.
- **Real MTA (D15, F-25):** source-IP registration and binding are unproven until a real adapter exists. The readiness gate (N6) guards selection but cannot verify the MTA's internal behaviour.

## 16. Operational Requirements and Follow-ups (Rev. 2)
| Item | Owner / when | Detail |
|---|---|---|
| DNSBL resolvers + licensing | Ops, before production | Non-public recursive resolver(s) in `send.dnsbl_resolvers`. Spamhaus DQS or another commercial agreement. Barracuda BRBL registration. Re-verified response-code tables (D5). |
| Warm-up schedule sign-off | Operations, before production | The provisional `send.warmup_schedule` must be reviewed and approved (D2). Its maximum must stay ≥ 150. |
| Seed IPs before enabling delivery | Deliverability staff, at deploy | At least one IP in each mapped shared pool, synced (`mtaReady`), before the worker is deployed. Otherwise every message waits (F-12). |
| Real MTA source-IP support | Engineering, before production | `setSendingIp` and `sourceIp` implemented in the real adapter, with deduplication by `messageId` across IPs confirmed (D15). |
| `blocklist_checks` growth review | Engineering, follow-up | Review growth rate, the `(ip_id\|domain_id, list_name, id)` indexes, and "last result" query plans before the volume becomes a problem. Any retention period is a product decision (D12). |
| Queued-age threshold | Done (N3) | `send.queued_age_alert_hours` = 24, confirmed. |
| Open sub-decisions | **Done (Rev. 4)** | O-1…O-4 are RESOLVED (§3.3a). |
| Future message-deletion paths | Engineering, standing rule | Any new path that deletes `send_messages` rows (for example partition drops) must delete the matching `send_message_alerts` rows in the same transaction (§3.4-L). |
| `send_message_alerts` growth | Engineering, follow-up | Bounded by message retention (rows are purged with their messages). Review together with the `blocklist_checks` growth review. |
| Real MTA versioned IP contract | Engineering, before production | `setSendingIp`/`getSendingIp` must be atomic, durable and version-guarded in the real adapter (N6). |
| Messaging-app alerts | Product and engineering, follow-up | FR-ADM-04 messaging channel via a new `alertSink` implementation (D6). |
| Detection latency | Ops awareness | Hourly polling (D4). The interval can be shortened later by changing the cron, at a higher query volume. |

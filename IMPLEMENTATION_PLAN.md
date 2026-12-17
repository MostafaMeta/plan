# Implementation Plan — Webmail Messages API (`mail/messages` + `MailServer`)

**Feature folder:** `AGENT/features/mail/webmail-messages/`
**Status:** Stage 1 — Revised with Confirmed Decisions (Q1–Q5); Awaiting Explicit Stage 1 Approval & Feature Branch Name
**Last Updated:** 2026-12-16
**Target Modules:** `src/modules/mail/messages/` + `src/integrations/mail-server/`

---

## 1. Scope, Requirements, and Acceptance Criteria

### 1.1 Business Goal
Personal (and Workspace) users can open `/mail` today, but the frontend falls back to hardcoded example messages because there is no HTTP API to list, read, flag, move, send, draft, or search messages, and the standard folders (`starred`, `sent`, `drafts`, `spam`, `trash`) return `404`. This task adds the own-mailbox webmail API layered on top of the `MailServer` integration interface and its in-memory `FakeMailServer` implementation so the frontend can remove its example data.

### 1.2 In-Scope Requirements (Task Description + Confirmed Decisions)
1. **Extend `MailServer` interface & `FakeMailServer` (`src/integrations/mail-server/`):**
   - Add webmail operations: `listFolders`, `listMessages(mailbox, folder, cursor, limit?)`, `getMessage`, `setFlags` (`read`, `starred`), `moveMessage` (`folder`, `trash`), `sendMessage`, `saveDraft`, and `search(mailbox, query, cursor?, limit?)`.
   - `FakeMailServer` stores webmail messages in memory, isolated per mailbox address, while remaining 100% compatible with existing `appendMessages`, `copyMailboxMessagesBatch`, `exportMailboxMessages`, `removeMailbox`, `resolveRecipient`, and `reset()`.
2. **`GET /api/v1/mail/folders`:**
   - Returns the caller's mailbox folders with unread counts (and total counts): `inbox`, `starred`, `sent`, `drafts`, `spam`, `trash`.
   - `starred` is a virtual view over starred messages excluding messages physically in `spam` or `trash` (**Confirmed Q4-A**).
3. **Message CRUD / Flags / Move:**
   - `GET /api/v1/mail/messages?folder=&cursor=&limit=` — cursor-paginated listing for any of the 6 folders (`inbox` default; `starred` excludes `spam` and `trash`).
   - `GET /api/v1/mail/messages/:id` — reads one message; if unread, marks it `read: true` **only** when the account access level is `full` and the mailbox status is `active`. When the account is `restricted` (`read-only`) or the mailbox is `disabled`, returns `200 OK` without modifying flags (**Confirmed Q2-A**).
   - `PATCH /api/v1/mail/messages/:id` — updates `{ read?, starred?, folder? }`. `folder` accepts **only** `"inbox" | "spam" | "trash"` and rejects `"starred"`, `"sent"`, and `"drafts"` with `422` (**Confirmed Q4-A**).
   - `DELETE /api/v1/mail/messages/:id` — moves the message to `trash` and returns `200 OK` with the updated message DTO; idempotent when the message is already in `trash` and **never** permanently deletes (**Confirmed Q3-A**).
4. **Sending & Drafts:**
   - `POST /api/v1/mail/messages/send` — `{ to, cc?, bcc?, subject, html?, text?, draftId? }`.
   - `POST /api/v1/mail/drafts` — creates a new draft (`201 Created`).
   - `PUT /api/v1/mail/drafts/:id` — updates an existing draft by URL ID (`200 OK`), returns `404 MESSAGE_NOT_FOUND` on unknown/foreign/non-draft ID, and never creates a draft implicitly. `PUT /api/v1/mail/drafts` (without `:id`) and body-based `draftId` updates are **not** supported (**Confirmed Q1-B**).
   - Refuse sending with `429 DAILY_LIMIT_EXCEEDED` when the mailbox's `daily_send_limit` is reached (`BR-03`, `§36.1`).
   - Refuse sending when the account status cannot send (`§25`), mailbox is disabled (`409 MAILBOX_NOT_ACTIVE`), or domain is not verified (`BR-19`, `409 DOMAIN_NOT_VERIFIED`).
   - Wire existing `personalAccountService.validateTestPeriodSendContent` via optional DI hook at `src/apps/wire-personal-deps.ts` so Personal 7-day test-period content restrictions return `422 PERSONAL_TEST_PERIOD_RESTRICTED_CONTENT` without affecting Workspace or post-test-period Personal accounts (**Confirmed Q5-A**).
5. **Search:**
   - `GET /api/v1/mail/search?q=&cursor=&limit=` — searches over subject, sender (`from` / `fromName`), and body (`text` / `html`) through `MailServer.search`, excluding messages in `spam` and `trash` (**Confirmed Q4-A**).
6. **Strict Own-Mailbox & Tenant Isolation:**
   - Every route operates strictly on the authenticated caller's own non-deleted `user` mailbox (`tenant_id` + `user_id`); accessing another user's or another tenant's message/draft ID returns `404 MESSAGE_NOT_FOUND`.
7. **Automated Tests (Jest with `FakeMailServer` only):**
   - Unit + route integration tests covering: folders & unread counts, list + cursor paging, read + conditional mark-read (`full`+`active` vs `restricted`/`disabled`), star/unstar, move folder & rejected targets (`starred`/`sent`/`drafts`), idempotent delete-to-trash, send (including sending from `draftId`, `+tag` recipient delivery, and Personal test-period content validation), draft create (`POST /drafts`) and update (`PUT /drafts/:id`), search (including Arabic smart search and `spam`/`trash` exclusion), daily send limit (`50` allowed / `51st` refused with `429` + concurrency), §25 account-status refusals, viewer isolation (`403`), and cross-user / cross-tenant isolation (`404`).

### 1.3 Acceptance Criteria
1. The Personal inbox lists messages from the API, and opening one marks it read (when account is `full` and mailbox is `active`).
2. `starred`, `sent`, `drafts`, `spam`, and `trash` return their messages (not `404`).
3. Sending works and the 51st message of a trial day (`daily_send_limit = 50`) is refused with `429`.
4. Search returns matching messages over subject, sender, and body (excluding `spam` and `trash`).
5. Another account's (or another user's) message or draft ID returns `404`.

### 1.4 Explicitly Out of Scope / Deferred
- Real MTA/IMAP/JMAP adapter implementation (`MAIL_SERVER_PROVIDER="real"` remains unimplemented until mail server software is chosen per Architecture §14, §20 and BR-26 Egypt data residency).
- Permanent message deletion (Trash expiry remains a mail-server retention policy per BRD §28).
- File attachments upload/download and Drive-link attachment helpers (`FR-WEB-06`).
- Undo send, scheduled send, snooze, confidential messages (`FR-PER-04`, `FR-PER-06`).
- Shared-mailbox webmail switching (Requirement 6 explicitly restricts every route to the caller's own mailbox).
- Automatic brand-signature HTML injection (`show_brand_signature`, BRD §36.1).
- Custom user folders, label-based message filtering, or IMAP/SMTP client protocol server (`FR-SEC-03`).
- Personal alias quota enforcement (`personal.aliases.max` — tracked separately in `KNOWN_LIMITATIONS_AND_RISKS.md`).

---

## 2. Review Findings and Relevant BRD / Schema Lesson References

### 2.1 Reference Matrix
| Source | Section / Item | Observed Requirement / Rule |
|---|---|---|
| `Mail_Real_BRD_v1.8` | `FR-WEB-01`, `FR-WEB-02`, `FR-WEB-07` | Read, compose, reply, forward, drafts, folders, spam, search; Arabic RTL + English support. |
| `Mail_Real_BRD_v1.8` | `FR-PER-02` | Smart Arabic search ignoring diacritics/tashkeel, hamzas (`أ/إ/آ`→`ا`), ta marbuta (`ة`→`ه`), and alif maqsura (`ى`→`ي`) (e.g., `مدرسه` matches `مدرسة`, `احمد` matches `أحمد`). |
| `Mail_Real_BRD_v1.8` | `FR-PER-08` | `+tag` addressing (`name+shop@domain`) — tags are never stored in MySQL; recipient addresses with `+tag` are valid outbound destinations and resolve to the base mailbox on inbound delivery. |
| `Mail_Real_BRD_v1.8` | `§36.1` | Personal daily send limits: Free `50` / Plus `300` / Pro `1,000` (clamped to `20` during 7-day Personal test period via `mailboxes.daily_send_limit`). |
| `Mail_Real_BRD_v1.8` | `BR-03` | Trial limits: `50` outgoing messages per day per mailbox (`mailboxes.daily_send_limit = 50`). |
| `Mail_Real_BRD_v1.8` | `§25` | Account status access matrix: `trial`/`active`/`past_due` → `full` (read + send); `restricted` → `read-only` (read allowed, send/write `403`); `suspended`/`cancelled`/`deleted`/`blocked` → `403` (`ACCOUNT_*`). |
| `Mail_Real_BRD_v1.8` | `BR-19` | Outbound sending is disallowed from a domain that is not fully verified (`SPF` + `DKIM`, i.e., `domains.status !== "verified"`). |
| `Mail_Real_BRD_v1.8` | `§26` | `mail.own` permission is granted to all 5 customer roles (`owner`, `admin`, `billing`, `developer`, `member`) and denied to `viewer` accounts (`FR-VWR-05` → `403`). |
| `Mail_Real_BRD_v1.8` | `BR-26` | Egypt data residency: all real mail-server operations and stored messages must reside in Egypt. |
| `Mail_Real_Schema_Lessons` | Lesson 13 `mail` (`mailboxes`) | Messages live on the mail server, **not** in MySQL. `mailboxes.daily_send_limit` holds the authoritative per-mailbox daily send cap (`> 0`). |
| `Mail_Real_Backend_Architecture` | `§14`, `§15`, `§20` | Single `MailServer` interface in `src/integrations/mail-server/` with fake in-memory adapter; cursor pagination `?limit=20&cursor=... -> { items, nextCursor }` (max 100); unified `{ code, message, details }` bilingual error envelope. |
| `MailReal-Desktop-Complete.html` | Screens `3.1`, `3.2`, `3.3`, `10.1` | Sidebar folders (`الوارد`, `المميزة`, `المرسلة`, `المسودات`, `المزعجة`, `المحذوفات`) with counts; message list shows sender name/address, date, subject, snippet, read/starred state; reading pane shows full headers (`from`, `to`, `cc`) + body; search highlights smart Arabic matching; compose shows `to`, `cc`, `bcc`, `subject`, body, send & draft save. |

### 2.2 Critical Codebase Findings (Verified Against Source)
1. **Method Name Collision on `FakeMailServer`:**
   - `src/integrations/mail-server/fake.mail-server.ts` line 645 currently defines a **synchronous test helper** named `listMessages(address: string): FakeMessage[]`, called in:
     - `src/integrations/mail-server/fake.mail-server.append.test.ts` (4 call sites)
     - `src/modules/mail/mail.deletion.jobs.test.ts` (8 call sites)
   - Adding async `listMessages(mailbox, folder, cursor, limit?)` to `MailServer` and `FakeMailServer` directly collides with this test helper.
   - **Resolution:** Rename the synchronous test helper to `peekMessages(address: string): FakeMessage[]` (consistent with existing `peekDomainRouting`, `peekMailboxAccess`, `peekMailboxFilters` in `FakeMailServer`) and update those 2 test files.
2. **Personal Mailbox Addressing (`buildMailServerAddress`):**
   - Personal mailboxes sit on a pre-verified temporary `personal_custom` subdomain (`ahmed.mailreal.eg` with `isTemporarySubdomain: true`), while their actual `MailServer` address is `ahmed@mailreal.eg` (resolved by `buildMailServerAddress` in `src/modules/mail/mail.addresses.ts`).
   - `src/modules/mail/messages/` **MUST** resolve the mailbox address via `buildMailServerAddress(mailbox)` with `domain: { select: { name: true, status: true, purpose: true, isTemporarySubdomain: true } }` so Personal users' messages match the exact address provisioned by `mail.jobs.ts` and `mailbox.personal.ts`.
3. **`STANDARD_FOLDERS` vs API Folder Slugs:**
   - `mail-server.interface.ts` exports `STANDARD_FOLDERS = { inbox: "INBOX", sent: "Sent", drafts: "Drafts", trash: "Trash", junk: "Junk" }`.
   - The webmail API uses lowercase slugs `inbox | starred | sent | drafts | spam | trash`. Mapping `spam <-> STANDARD_FOLDERS.junk ("Junk")` preserves full backward compatibility with `appendMessages`, `exportMailboxMessages`, `filter-semantics.ts`, and `copyMailboxMessagesBatch`.
4. **Existing Uncommitted Git State (Continuity Check):**
   - Active branch is `feat/personal-meeting-rules` (`HEAD 15d92d7`); `docs/postman/Mail-Real all team.postman.json` has a pre-existing uncommitted local modification (`+154 / -4713` lines). This file remains untouched during Stage 1 and must be preserved when creating the feature branch in Stage 2.
5. **Existing Reusable Security & Error Infrastructure:**
   - `ERROR_CODES.DAILY_LIMIT_EXCEEDED` (`429`) already exists in `src/core/errors/error-codes.ts`, `messages.en.ts`, and `messages.ar.ts`, and `src/core/http/error-handler.ts` automatically sets the `Retry-After` header whenever `details.retryAfterSeconds` is passed on a `429` `AppError`.
   - `src/core/logger/logger.ts` already redacts `html`, `text`, `*.html`, `*.text`, `req.body.html`, `req.body.text`, `raw`, `*.raw`, `attachments`, `*.attachments`.
   - `src/core/security/html-sanitizer.ts` already provides restrictive HTML sanitization (`sanitizeHtml`, `isEffectivelyEmptyHtml`) with RTL `dir` support.
   - `src/modules/personal/accounts/account.service.ts` already exposes `validateTestPeriodSendContent(tenantId, content)` (explicitly designed to be called by the outbound-send path).

---

## 3. Confirmed Requirements, Proposed Decisions, Unresolved Questions & Decision History

### 3.1 Confirmed Requirements & User Decisions (Authoritative)
- **Storage boundary:** Messages live on `MailServer` (not in MySQL); zero DB/Prisma schema or migration changes.
- **Folders:** All 6 folders (`inbox`, `starred`, `sent`, `drafts`, `spam`, `trash`) are returned by `GET /api/v1/mail/folders` with unread counts and queryable via `GET /api/v1/mail/messages?folder=`.
- **Cursor pagination:** `GET /api/v1/mail/messages` and `GET /api/v1/mail/search` support `?cursor=&limit=` (default `20`, max `100`) returning `{ items, nextCursor }`.
- **Guards & isolation:** Every route requires `requireAuth`, `requireStatus("read-only" | "full")`, and `requireRole("mail.own")` (blocks viewer accounts with `403`, allows all 5 customer roles and Personal owners), and operates strictly on the caller's own non-deleted `user` mailbox (`tenant_id` + `user_id`). Any unknown or foreign user/tenant message/draft ID returns `404 MESSAGE_NOT_FOUND`.
- **Daily send limit & send guards:** Sending enforces `mailbox.dailySendLimit` atomically (`429 DAILY_LIMIT_EXCEEDED` + `Retry-After`), §25 account status (`403`), active mailbox (`409 MAILBOX_NOT_ACTIVE`), and verified domain (`BR-19`, `409 DOMAIN_NOT_VERIFIED`).
- **Logging hygiene:** `FakeMailServer.calls` and application logs never record message bodies (`html`, `text`, `raw`).
- **Q1 (Confirmed — Option B):** Draft routes are strictly `POST /api/v1/mail/drafts` (create, `201`) and `PUT /api/v1/mail/drafts/:id` (update existing draft by URL ID, `200`). Do **not** implement `PUT /api/v1/mail/drafts` or body-based `draftId` draft updates. `PUT /api/v1/mail/drafts/:id` updates only a draft in the caller's own mailbox, returns `404 MESSAGE_NOT_FOUND` for unknown/foreign/non-draft IDs, never creates implicitly, and preserves strict validation and incremental autosave.
- **Q2 (Confirmed — Option A):** `GET /api/v1/mail/messages/:id` marks an unread message `read: true` **only** when `ctx.actor.accessLevel === "full"` and `mailbox.status === "active"`. When the account is `restricted` (`read-only`) or the mailbox is `disabled`, it returns `200 OK` with the message without modifying flags.
- **Q3 (Confirmed — Option A):** `DELETE /api/v1/mail/messages/:id` moves the message to `trash` and returns `200 OK` with the updated message DTO (`folder: "trash"`). Deleting a message already in `trash` is an idempotent `200 OK` no-op; this endpoint never permanently deletes messages.
- **Q4 (Confirmed — Option A):** `starred` is a virtual view based on `starred: true`, excluding messages physically in `spam` or `trash`. `GET /api/v1/mail/search` excludes messages in `spam` and `trash` and searches the remaining folders (`inbox`, `sent`, `drafts`). `PATCH /api/v1/mail/messages/:id` accepts `folder` values `"inbox" | "spam" | "trash"` only and rejects `"starred"`, `"sent"`, and `"drafts"` with `422`.
- **Q5 (Confirmed — Option A):** Wire existing `personalAccountService.validateTestPeriodSendContent` into `POST /api/v1/mail/messages/send` via an optional DI hook (`configureMailSendContentValidator`) configured at `src/apps/wire-personal-deps.ts` (zero circular dependencies, zero duplicated logic). Applies Personal 7-day test-period restrictions (`422 PERSONAL_TEST_PERIOD_RESTRICTED_CONTENT`) without altering Workspace or post-test-period Personal accounts.

### 3.2 Implementation Defaults (Non-Contradicted Technical Conventions)
1. **Rename `FakeMailServer.listMessages` helper → `peekMessages`:** Resolves collision with the new async `MailServer.listMessages` method, matching `peekDomainRouting`/`peekMailboxAccess`/`peekMailboxFilters`; updates `fake.mail-server.append.test.ts` and `mail.deletion.jobs.test.ts`.
2. **Response Envelopes & DTO Shapes:**
   - `GET /api/v1/mail/folders` → `{ items: [{ id, unreadCount, totalCount }] }` in fixed order `["inbox", "starred", "sent", "drafts", "spam", "trash"]`.
   - `GET /api/v1/mail/messages` & `GET /api/v1/mail/search` → `{ items: MailMessageSummary[], nextCursor: string | null }` ordered newest-first (`date DESC, id DESC`). Summary omits full `html`/`text` and includes `snippet` (plain text, up to 160 chars).
   - `GET /api/v1/mail/messages/:id`, `PATCH /api/v1/mail/messages/:id`, `DELETE /api/v1/mail/messages/:id`, `POST /api/v1/mail/messages/send` (`201`), `POST /api/v1/mail/drafts` (`201`), `PUT /api/v1/mail/drafts/:id` (`200`) → direct `MailMessage` DTO (matching `contacts`, `settings`, `mailboxes`).
3. **HTML Sanitization on Send & Draft:** Sanitize `html` via existing `sanitizeHtml` (`src/core/security/html-sanitizer.ts`), preserving safe formatting, links, https images, and RTL `dir`.
4. **Smart Arabic Search (`FR-PER-02`):** Pure zero-dependency Arabic normalizer (strips tashkeel/tatweel, normalizes `أ/إ/آ/ٱ→ا`, `ة→ه`, `ى→ي`, case-insensitive Latin) in `FakeMailServer.search` (documented in `[REAL-MS]` contract).
5. **Local Delivery in `FakeMailServer.sendMessage`:** Stores the sent copy in sender's `Sent` (`read: true`), removes `draftId` if provided, and resolves each recipient (`to`, `cc`, `bcc`) via `resolveRecipient` (which strips `+tag` per `FR-PER-08` and resolves aliases/groups/catch-all) to deliver an unread copy to any matching local fake mailbox's `INBOX` (applying stored `MailboxFilters` when configured). External recipients succeed cleanly.
6. **New Error Codes:** Add `MESSAGE_NOT_FOUND` (`404`) and `INVALID_CURSOR` (`422`) with localized English and Arabic messages in `error-codes.ts`, `messages.en.ts`, and `messages.ar.ts`.

### 3.3 Unresolved Questions
**None.** All five material questions (`Q1`–`Q5`) have been explicitly confirmed by the user.

### 3.4 Decision History
| Date | ID | Confirmed Choice | Impact on Plan & Implementation |
|---|---|---|---|
| 2026-12-16 | Q1 | **Option B** (`POST /drafts` + `PUT /drafts/:id` only) | Removed `PUT /api/v1/mail/drafts` and body-based `draftId` update schema; `PUT /drafts/:id` strictly updates an existing own draft (`404` otherwise, never creates implicitly). |
| 2026-12-16 | Q2 | **Option A** (Conditional auto-mark read on `GET /:id`) | `GET /messages/:id` calls `setFlags({ read: true })` only when `accessLevel === "full"` and `mailbox.status === "active"`; `restricted` / `disabled` returns `200` with flags untouched. |
| 2026-12-16 | Q3 | **Option A** (Idempotent `DELETE` → `trash`, `200 OK` DTO) | `DELETE /messages/:id` moves to `trash` and returns `200` with updated DTO; deleting an already-trashed message is an idempotent `200` no-op; never permanently deletes. |
| 2026-12-16 | Q4 | **Option A** (`spam`/`trash` excluded from `starred` & `search`; `PATCH` move limited to `inbox \| spam \| trash`) | `listFolders`, `listMessages("starred")`, and `search` exclude `spam` and `trash`; `patchMessageSchema` restricts `folder` to `"inbox" \| "spam" \| "trash"` (`starred`/`sent`/`drafts` → `422`). |
| 2026-12-16 | Q5 | **Option A** (Wire `personalAccountService.validateTestPeriodSendContent` via DI) | Added optional `configureMailSendContentValidator` hook in `mail/messages` wired from `src/apps/wire-personal-deps.ts`, enforcing `422 PERSONAL_TEST_PERIOD_RESTRICTED_CONTENT` before daily quota reservation with 0 circular deps. |

---

## 4. Existing Functionality and Components to Reuse

| Component | Path | How Reused |
|---|---|---|
| `MailServer` & `FakeMailServer` | `src/integrations/mail-server/` | Extended in-place with webmail methods, reusing `normalizeMailboxAddress`, `STANDARD_FOLDERS`, `resolveRecipient`, `applyMailboxFilters`, `recordCall`, `checkFailure`, `simulateFailure`, `reset()`. |
| `buildMailServerAddress` | `src/modules/mail/mail.addresses.ts` | Resolves exact mail-server address for both Personal (`personal_custom` temporary subdomain → `localPart@personal.domain`) and Workspace (`localPart@domain.name`) mailboxes. |
| `requireAuth`, `requireStatus`, `requireRole` | `src/core/auth/` | Standard guard chain: `requireAuth` → `requireStatus("read-only" \| "full")` → `requireRole("mail.own")`. |
| `validate` | `src/core/http/validate.ts` | Zod request validation for `params`, `query`, and `.strict()` `body`. |
| `AppError`, `ERROR_CODES`, `errorHandler` | `src/core/errors/`, `src/core/http/error-handler.ts` | Reuses `DAILY_LIMIT_EXCEEDED` (auto `Retry-After`), `MAILBOX_NOT_FOUND`, `MAILBOX_NOT_ACTIVE`, `DOMAIN_NOT_VERIFIED`, `EMAIL_CONTENT_REQUIRED`, `PERSONAL_TEST_PERIOD_RESTRICTED_CONTENT`, `VALIDATION_FAILED`, `SERVICE_UNAVAILABLE`. |
| `sanitizeHtml` | `src/core/security/html-sanitizer.ts` | Sanitizes HTML bodies on send and draft save. |
| `redisConnection` | `src/core/queue/connection.ts` | Atomic Redis Lua daily send counter in non-test environments (matching `rate-limit.ts` / `tier.service.ts` test-mode memory pattern). |
| `forTenant` / `db` | `src/core/db/tenant-scope.ts`, `src/core/db/client.ts` | Tenant-scoped own-mailbox lookup (`tenantId` + `userId` + `kind: "user"` + `status: { not: "deleted" }`). |
| `personalAccountService.validateTestPeriodSendContent` | `src/modules/personal/accounts/account.service.ts` | Wired via optional DI hook in `src/apps/wire-personal-deps.ts` (**Confirmed Q5-A**). |

---

## 5. Files / Modules to Create or Modify and Their Responsibilities

### 5.1 Files to Create (`src/modules/mail/messages/`)
| File | Responsibility |
|---|---|
| `src/modules/mail/messages/index.ts` | Public exports for the messages sub-module (`messageRoutes`, `folderRoutes`, `draftRoutes`, `searchRoutes`, `messageService`, `MessageService`, `DailySendLimiter`, `configureMailSendContentValidator`, DTO types). |
| `src/modules/mail/messages/message.schemas.ts` | Strict Zod schemas for params (`messageIdParamSchema`), queries (`listMessagesQuerySchema`, `searchMessagesQuerySchema`), and bodies (`patchMessageSchema`, `sendMessageSchema`, `createDraftSchema`, `updateDraftSchema` — no `draftId` body field on draft create/update). |
| `src/modules/mail/messages/daily-send-limiter.ts` | Per-mailbox UTC-day send counter enforcing `mailboxes.daily_send_limit`: atomic Redis Lua script (`reserve` + `release`) in non-test environments, atomic in-memory store with `reset()` in `NODE_ENV=test` / injected unit tests; computes `retryAfterSeconds` until next UTC midnight. |
| `src/modules/mail/messages/message.repository.ts` | Tenant-scoped read-only own-mailbox lookup (`findOwnMailboxForWebmail(tenantId, userId)` returning `id`, `tenantId`, `userId`, `status`, `localPart`, `dailySendLimit`, `domain { name, status, purpose, isTemporarySubdomain }`, `user { fullName }`). |
| `src/modules/mail/messages/message.service.ts` | Core webmail business logic: resolves caller's own mailbox & `buildMailServerAddress`, enforces mailbox/domain status, invokes optional `sendContentValidator` (Q5-A), enforces daily send limit, sanitizes HTML, performs conditional auto-mark-read on `getMessage` (Q2-A), idempotent delete-to-trash (Q3-A), strict `PUT /drafts/:id` update (Q1-B), `draftId` verification on send, cursor error translation, and delegates to `MailServer`. |
| `src/modules/mail/messages/message.controller.ts` | Thin Express handlers delegating to `MessageService` and writing HTTP statuses (`200`, `201`). |
| `src/modules/mail/messages/message.routes.ts` | Express routers (`folderRoutes`, `messageRoutes`, `draftRoutes`, `searchRoutes`) with `requireAuth`, `requireStatus`, `requireRole("mail.own")`, and `validate`. Registers `POST /send` before `/:id`, and mounts only `POST /` and `PUT /:id` on `draftRoutes` (Q1-B). |
| `src/modules/mail/messages/message.service.test.ts` | Unit tests covering service logic, conditional mark-read (Q2-A), idempotent delete-to-trash (Q3-A), `PUT /drafts/:id` (Q1-B), Personal test-period content validator hook (Q5-A), daily send limit (50 allowed / 51st → 429 + concurrency + rollback on pre-send failure), Personal vs Workspace address resolution, disabled mailbox (409), unverified domain (409), cross-user/cross-tenant isolation (404), `+tag` delivery, Arabic smart search & `spam`/`trash` exclusion (Q4-A). |
| `src/modules/mail/messages/message.routes.test.ts` | Supertest route integration tests over `app` + `FakeMailServer` covering all 9 endpoints, status codes, `.strict()` validation (422), rejection of `PUT /api/v1/mail/drafts` without `:id` (404) and body `draftId` on `PUT /drafts/:id` (422), §25 account statuses (`trial`/`active`/`past_due`/`restricted`/`suspended`/`cancelled`/`blocked`), viewer isolation (403), daily limit 51st message (429 + `Retry-After`), cursor pagination, `starred`/`search` exclusions, `PATCH` folder target restrictions, and cross-account isolation (404). |
| `src/integrations/mail-server/fake.mail-server.messages.test.ts` | Dedicated unit tests for the new `FakeMailServer` webmail methods (`listFolders`, `listMessages`, `getMessage`, `setFlags`, `moveMessage`, `sendMessage`, `saveDraft`, `search`, cursor pagination, `spam`/`trash` exclusion from `starred` and `search`, Arabic normalization, `+tag` delivery, call-log content redaction, `reset()`). |

### 5.2 Files to Modify
| File | Change |
|---|---|
| `src/integrations/mail-server/mail-server.interface.ts` | Add webmail folder/message types (`MailFolder`, `PhysicalMailFolder`, `MovableMailFolder`, `MailFolderSummary`, `MailMessageSummary`, `MailMessage`, `MailMessageListResult`, `MailMessageFlagsUpdate`, `SendWebmailMessageInput`, `SaveDraftInput`), `MailServerInvalidCursorError`, and the 8 new methods on `MailServer` with normative `[REAL-MS]` & `BR-26` JSDoc. |
| `src/integrations/mail-server/fake.mail-server.ts` | Rename internal helper `listMessages` → `peekMessages`; enrich `FakeMessage` with optional webmail fields; implement `listFolders`, `listMessages`, `getMessage`, `setFlags`, `moveMessage`, `sendMessage`, `saveDraft`, `search`, plus test helper `seedMessage(address, input)` and Arabic search normalizer; keep metadata-only `recordCall`. |
| `src/integrations/mail-server/index.ts` | Forward the 8 new methods through the `mailServer` proxy object. |
| `src/integrations/mail-server/fake.mail-server.append.test.ts` | Update 4 calls from `server.listMessages(ADDR)` → `server.peekMessages(ADDR)`. |
| `src/modules/mail/mail.deletion.jobs.test.ts` | Update 8 calls from `fakeMailServer.listMessages(DST_ADDR)` → `fakeMailServer.peekMessages(DST_ADDR)`. |
| `src/modules/mail/mail.router.ts` | Mount `/folders`, `/messages`, `/drafts`, and `/search` routers. |
| `src/modules/mail/index.ts` | Export `configureMailSendContentValidator` (and public messages exports) for composition-root DI wiring. |
| `src/apps/wire-personal-deps.ts` | Wire `configureMailSendContentValidator((tenantId, content) => personalAccountService.validateTestPeriodSendContent(tenantId, content))` (**Confirmed Q5-A**). |
| `src/core/errors/error-codes.ts` | Add `MESSAGE_NOT_FOUND` (404) and `INVALID_CURSOR` (422). |
| `src/core/errors/messages.en.ts` | Add English localized messages for `MESSAGE_NOT_FOUND` and `INVALID_CURSOR`. |
| `src/core/errors/messages.ar.ts` | Add Arabic localized messages for `MESSAGE_NOT_FOUND` and `INVALID_CURSOR`. |
| `src/modules/identity/auth/viewer-isolation.routes.test.ts` | Add webmail endpoints (`/api/v1/mail/folders`, `/api/v1/mail/messages`, `/api/v1/mail/search`) to the viewer-isolation matrix (`FR-VWR-05`). |

---

## 6. Integrations and Dependencies

- **Module Boundary (0 Circular Dependencies):**
  - `src/modules/mail/messages/` imports ONLY from:
    - `src/core/*` (`auth`, `context`, `db`, `errors`, `http`, `logger`, `queue`, `security`)
    - `src/integrations/mail-server/index.js`
    - `src/modules/mail/mail.addresses.js`
    - `src/config/constants.js` / `src/config/env.js`
  - Zero imports from `identity`, `billing`, `catalog`, `personal`, `domains`, `meetings`, `send`, or `storage`.
  - Personal test-period content validation (`Q5-A`) is injected strictly at the composition root (`src/apps/wire-personal-deps.ts`) via `configureMailSendContentValidator`, matching the existing `configureMailSendLimitResolver` pattern.
  - `npm run check:circular` (`madge --circular --extensions ts src`) will remain at `0` cycles.
- **External Integrations:**
  - `MailServer` interface (`FakeMailServer` in dev/test; `[REAL-MS]` contract documented for future Egypt-hosted MTA/IMAP/JMAP adapter).
  - `redisConnection` (for production atomic daily send counter; bypassed cleanly in `NODE_ENV=test` with in-memory store).

---

## 7. Database and Prisma Schema Changes

**None.** Per `Mail_Real_Schema_Lessons` Lesson 13 (`mail`), messages live on the mail server and not in MySQL. All required metadata (`mailboxes.daily_send_limit`, `mailboxes.status`, `mailboxes.kind`, `mailboxes.user_id`, `mailboxes.tenant_id`, `domains.status`, `domains.purpose`, `domains.is_temporary_subdomain`) already exists in `prisma/schema/mail.prisma` and `prisma/schema/domains.prisma`.

- No Prisma schema edits.
- No migration files.
- No seed edits.
- No Pre-PR Verification Gate required for database migrations or `prisma generate`.

---

## 8. API Endpoints and Validation Changes

All endpoints are mounted under `/api/v1/mail` in `src/modules/mail/mail.router.ts`.

### 8.1 Endpoint Summary
| Method | Full Mounted Path | Guards | Validation | Success |
|---|---|---|---|---|
| `GET` | `/api/v1/mail/folders` | `requireAuth`, `requireStatus("read-only")`, `requireRole("mail.own")` | None | `200 { items: MailFolderSummary[] }` |
| `GET` | `/api/v1/mail/messages` | `requireAuth`, `requireStatus("read-only")`, `requireRole("mail.own")` | `query: listMessagesQuerySchema` | `200 { items: MailMessageSummary[], nextCursor }` |
| `POST` | `/api/v1/mail/messages/send` | `requireAuth`, `requireStatus("full")`, `requireRole("mail.own")` | `body: sendMessageSchema` (`.strict()`) | `201 MailMessage` |
| `GET` | `/api/v1/mail/messages/:id` | `requireAuth`, `requireStatus("read-only")`, `requireRole("mail.own")` | `params: messageIdParamSchema` | `200 MailMessage` |
| `PATCH` | `/api/v1/mail/messages/:id` | `requireAuth`, `requireStatus("full")`, `requireRole("mail.own")` | `params`, `body: patchMessageSchema` (`.strict()`) | `200 MailMessage` |
| `DELETE` | `/api/v1/mail/messages/:id` | `requireAuth`, `requireStatus("full")`, `requireRole("mail.own")` | `params: messageIdParamSchema` | `200 MailMessage` *(idempotent move to `trash`, Q3-A)* |
| `POST` | `/api/v1/mail/drafts` | `requireAuth`, `requireStatus("full")`, `requireRole("mail.own")` | `body: createDraftSchema` (`.strict()`) | `201 MailMessage` |
| `PUT` | `/api/v1/mail/drafts/:id` | `requireAuth`, `requireStatus("full")`, `requireRole("mail.own")` | `params: messageIdParamSchema`, `body: updateDraftSchema` (`.strict()`) | `200 MailMessage` *(Q1-B: update only, never creates)* |
| `GET` | `/api/v1/mail/search` | `requireAuth`, `requireStatus("read-only")`, `requireRole("mail.own")` | `query: searchMessagesQuerySchema` | `200 { items: MailMessageSummary[], nextCursor }` |

*(Note per Confirmed Q1-B: `PUT /api/v1/mail/drafts` without `:id` is intentionally NOT implemented.)*

### 8.2 Detailed Validation Rules
- **Email validator helper:** lowercase trimmed RFC-compliant email allowing `+tag` (`z.string().trim().toLowerCase().email().max(254)`).
- **`listMessagesQuerySchema`:**
  - `folder`: `z.enum(["inbox", "starred", "sent", "drafts", "spam", "trash"]).default("inbox")`
  - `cursor`: `z.string().trim().min(1).max(512).optional()`
  - `limit`: `z.coerce.number().int().min(1).max(100).default(20)`
- **`messageIdParamSchema`:**
  - `id`: `z.string().trim().min(1).max(128).regex(/^[a-zA-Z0-9._:-]+$/)` (opaque mail-server message/draft ID, rejecting whitespace/path traversal).
- **`patchMessageSchema` (`.strict()`):**
  - `read`: `z.boolean().optional()`
  - `starred`: `z.boolean().optional()`
  - `folder`: `z.enum(["inbox", "spam", "trash"]).optional()` (**Confirmed Q4-A**: `"starred"`, `"sent"`, and `"drafts"` are rejected with `422`)
  - `.refine(data => data.read !== undefined || data.starred !== undefined || data.folder !== undefined)` (at least one field required).
- **`sendMessageSchema` (`.strict()`):**
  - `to`: `z.array(emailSchema).min(1).max(50)`
  - `cc`: `z.array(emailSchema).max(50).optional().default([])`
  - `bcc`: `z.array(emailSchema).max(50).optional().default([])`
  - `subject`: `z.string().trim().min(1).max(255)`
  - `html`: `z.string().max(500_000).optional()`
  - `text`: `z.string().max(500_000).optional()`
  - `draftId`: `z.string().trim().min(1).max(128).optional()` *(optional existing draft to consume on send)*
  - Refinements: total recipients `to.length + cc.length + bcc.length <= 100`; at least one of `html?.trim()` or `text?.trim()` must be non-empty (`EMAIL_CONTENT_REQUIRED`).
- **`createDraftSchema` and `updateDraftSchema` (`.strict()`, Confirmed Q1-B):**
  - No `draftId` field in the request body (unknown fields rejected with `422`).
  - `to`: `z.array(emailSchema).max(50).optional().default([])`
  - `cc`: `z.array(emailSchema).max(50).optional().default([])`
  - `bcc`: `z.array(emailSchema).max(50).optional().default([])`
  - `subject`: `z.string().max(255).optional().default("")`
  - `html`: `z.string().max(500_000).optional()`
  - `text`: `z.string().max(500_000).optional()`
  - Refinement: total recipients `<= 100`.
  - All fields optional to support incremental autosave while still enforcing `.strict()`.
- **`searchMessagesQuerySchema`:**
  - `q`: `z.string().trim().min(1).max(200)`
  - `cursor`: `z.string().trim().min(1).max(512).optional()`
  - `limit`: `z.coerce.number().int().min(1).max(100).default(20)`

---

## 9. Authentication, Authorization, Security, and Tenant Isolation

1. **Authentication & Session Scope:**
   - Every route uses `requireAuth` (rejects unauthenticated with `401` and `pre_domain` sessions with `403 PRE_DOMAIN_SESSION_RESTRICTED`).
2. **Account Status (§25):**
   - Reads (`GET /folders`, `GET /messages`, `GET /messages/:id`, `GET /search`): `requireStatus("read-only")` → allows `trial`, `active`, `past_due`, `restricted`; refuses `suspended`, `cancelled`, `deleted`, `blocked`.
   - Writes & Sends (`PATCH`, `DELETE`, `POST /send`, `POST /drafts`, `PUT /drafts/:id`): `requireStatus("full")` → allows `trial`, `active`, `past_due`; refuses `restricted` (`403 FORBIDDEN`), `suspended` (`403 ACCOUNT_SUSPENDED`), `cancelled` (`403 ACCOUNT_CANCELLED`), `deleted` (`403 ACCOUNT_DELETED`), `blocked` (`403 ACCOUNT_BLOCKED`).
   - **Conditional Auto-Mark Read (Confirmed Q2-A):** On `GET /api/v1/mail/messages/:id`, if `message.read === false`, `setFlags(..., { read: true })` is invoked **only** when `ctx.actor.accessLevel === "full"` and `mailbox.status === "active"`. In `restricted` (`read-only`) status or when `mailbox.status === "disabled"`, the message is returned with `200 OK` and its flags remain untouched.
3. **RBAC & Viewer Isolation (§26, FR-VWR-05):**
   - Every route enforces `requireRole("mail.own")`, admitting all 5 customer roles (`owner`, `admin`, `billing`, `developer`, `member`) and Personal owners, while denying Viewer accounts (`role: null`) with `403 FORBIDDEN`.
4. **Own-Mailbox Ownership & Tenant Isolation:**
   - The caller never supplies a `mailboxId`, `tenantId`, or `userId`.
   - `MessageRepository.findOwnMailboxForWebmail(tenantId, userId)` queries `forTenant(tenantId).mailbox.findFirst({ where: { tenantId, userId, kind: "user", status: { not: "deleted" } }, ... })`.
   - Every `MailServer` call receives ONLY the resolved address of that caller's own mailbox.
   - `FakeMailServer` partitions all messages by normalized mailbox address. If User B calls `GET/PATCH/DELETE /api/v1/mail/messages/<UserA_id>`, `PUT /api/v1/mail/drafts/<UserA_draftId>`, or sends with `draftId: <UserA_draftId>`, the lookup in User B's mailbox returns `null` → `404 MESSAGE_NOT_FOUND` (zero existence leak across users or tenants).
5. **Mailbox, Domain & Personal Test-Period Send Guards:**
   - Write/send operations refuse `mailbox.status !== "active"` with `409 MAILBOX_NOT_ACTIVE`.
   - `send` refuses `domain.status !== "verified"` with `409 DOMAIN_NOT_VERIFIED` (`BR-19`).
   - `send` invokes the optional `sendContentValidator` DI hook (**Confirmed Q5-A**, wired to `personalAccountService.validateTestPeriodSendContent` in `src/apps/wire-personal-deps.ts`) **before** reserving daily send quota, returning `422 PERSONAL_TEST_PERIOD_RESTRICTED_CONTENT` on violation for active Personal test-period accounts while passing Workspace and post-test-period Personal accounts unchanged.
6. **XSS & Content Hygiene:**
   - `html` inputs are sanitized via `sanitizeHtml` before storage/delivery.
   - Message bodies (`html`, `text`), subjects, and raw payloads are never logged in `logger` or `FakeMailServer.calls`.

---

## 10. Concurrency Risks, Invariants, Locking (`L1` → `L8`), Constraints, and Retry Strategy

### 10.1 Shared Resource & Invariant: Daily Send Limit (`mailboxes.daily_send_limit`)
- **Invariant:** A mailbox MUST NOT send more than `mailbox.dailySendLimit` messages in a single UTC day (`BR-03`: 50/day on trial; `§36.1`: 50/300/1000 on Personal; 20 during Personal test period).
- **Race Condition:** Two or more simultaneous `POST /api/v1/mail/messages/send` requests from the same user when `currentUsage === dailySendLimit - 1` could both pass a non-atomic read-then-increment check and exceed the limit (e.g., 51st message accepted).
- **Concurrency Control:**
  - **Production (Redis):** Single atomic Lua `EVAL` script (`check + INCR + EXPIRE` in one Redis command — zero TOCTOU window across concurrent API instances). Key: `mail:daily-send:{mailboxId}:{YYYY-MM-DD}`, TTL = seconds until next UTC midnight + 60s.
    ```lua
    local current = tonumber(redis.call("GET", KEYS[1]) or "0")
    local limit = tonumber(ARGV[1])
    local ttl = tonumber(ARGV[2])
    if current + 1 > limit then
      return {0, current}
    end
    local nextVal = redis.call("INCR", KEYS[1])
    if nextVal == 1 then
      redis.call("EXPIRE", KEYS[1], ttl)
    end
    return {1, nextVal}
    ```
  - **Tests (`NODE_ENV=test`):** Synchronous check-and-increment in an in-memory map (single-threaded Node event loop — zero `await` between check and increment), so `Promise.all` concurrent send tests strictly admit `dailySendLimit` and reject all excess requests with `429 DAILY_LIMIT_EXCEEDED`.
  - **Pre-Reserve Validation & Release Policy:**
    1. Validate mailbox active, domain verified, Personal test-period content (Q5-A), and `draftId` existence in caller's `drafts` folder **before** reserving a daily send slot so invalid/rejected requests never consume quota.
    2. Reserve 1 daily slot atomically via `dailySendLimiter.reserve(mailbox.id, mailbox.dailySendLimit)`.
    3. If `mailServer.sendMessage(...)` throws a definitive pre-send validation error (`MailServerValidationError` or missing draft race), call `dailySendLimiter.release(mailbox.id, utcDay)` (Lua safe decrement floored at `0`).
    4. On ambiguous/unknown transport failure, do **not** blindly retry sending (non-idempotent external side effect).
  - **Fail-Closed Policy:** If Redis is unavailable in non-test environments, throw `503 SERVICE_UNAVAILABLE` rather than bypassing `BR-03` daily send limits.
- **InnoDB Row Locks (`L1` → `L8`):**
  - No MySQL writes occur in this feature (read-only lookup on `mailboxes` + `domains` + `users`), so no InnoDB row locks are acquired and no deadlock risk with `L1`–`L8` exists.
- **Concurrent Draft Send / Update:**
  - `FakeMailServer` executes draft lookup + send + draft deletion synchronously inside `sendMessage` with no `await` gap, preventing double-send of the same `draftId` in tests. Real adapters (`[REAL-MS]`) must perform draft consumption atomically or idempotently.

---

## 11. Error Handling, Logging, and Background-Job Behavior

### 11.1 Error Mapping
| Condition | HTTP | Error Code | Notes |
|---|---|---|---|
| Unauthenticated | `401` | `UNAUTHORIZED` | `requireAuth` |
| `pre_domain` session | `403` | `PRE_DOMAIN_SESSION_RESTRICTED` | `requireAuth` |
| Viewer account / missing role | `403` | `FORBIDDEN` | `requireRole("mail.own")` |
| Restricted tenant on write/send | `403` | `FORBIDDEN` | `requireStatus("full")` |
| Suspended / Cancelled / Deleted / Blocked | `403` | `ACCOUNT_SUSPENDED` / `_CANCELLED` / `_DELETED` / `_BLOCKED` | `requireStatus` |
| Caller has no non-deleted user mailbox | `404` | `MAILBOX_NOT_FOUND` | `MessageService` |
| Unknown or foreign message/draft ID (or non-draft on `PUT /drafts/:id` / `send.draftId`) | `404` | `MESSAGE_NOT_FOUND` | `MessageService` |
| Disabled mailbox on write/send | `409` | `MAILBOX_NOT_ACTIVE` | `MessageService` |
| Unverified/degraded domain on send (`BR-19`) | `409` | `DOMAIN_NOT_VERIFIED` | `MessageService` |
| Invalid body/query/params, empty `PATCH`, `PATCH` folder `starred`/`sent`/`drafts`, unknown body fields (`.strict()`) | `422` | `VALIDATION_FAILED` / `EMAIL_CONTENT_REQUIRED` | Zod `validate` |
| Malformed pagination cursor | `422` | `INVALID_CURSOR` | `MailServerInvalidCursorError` → `AppError` |
| Personal 7-day test-period restricted content (`Q5-A`) | `422` | `PERSONAL_TEST_PERIOD_RESTRICTED_CONTENT` | `personalAccountService.validateTestPeriodSendContent` |
| Daily send limit reached (`BR-03`, `§36.1`) | `429` | `DAILY_LIMIT_EXCEEDED` | Includes `dailyLimit`, `currentUsage`, `retryAfterSeconds` + `Retry-After` header |
| Daily limiter store unavailable (non-test) | `503` | `SERVICE_UNAVAILABLE` | Fail-closed |

### 11.2 Logging & Redaction
- Log metadata only (`requestId`, `tenantId`, `userId`, `mailboxId`, `messageId`, `folder`, `recipientCount`).
- Never log `html`, `text`, `subject`, `raw`, or recipient email addresses in structured logs.
- `FakeMailServer.recordCall` records only counts/IDs/lengths (`toCount`, `ccCount`, `bccCount`, `draftId`, `queryLength`) — never `html`, `text`, `subject`, or raw search text.

### 11.3 Background Jobs & Events
- **None.** All webmail operations are synchronous request/response calls against `MailServer`.

---

## 12. Automated Testing Strategy

All tests run offline in Jest against `FakeMailServer` (Requirement 7 — no live MySQL or Redis required):

1. **`src/integrations/mail-server/fake.mail-server.messages.test.ts`:**
   - `listFolders` returns all 6 folders in canonical order with accurate unread/total counts; `starred` counts exclude starred messages in `spam` and `trash` (**Q4-A**).
   - `listMessages` returns newest-first pages with opaque cursor paging (no duplicate or skipped items across page boundaries), throws `MailServerInvalidCursorError` on malformed cursor, and `folder="starred"` excludes `spam` and `trash` (**Q4-A**).
   - `getMessage` returns full message (`html`, `text`) and `null` for unknown or other mailbox's message ID.
   - `setFlags` toggles `read` and `starred`, updating unread counts and `starred` virtual view immediately.
   - `moveMessage` moves between physical folders (`inbox`, `spam`, `trash`), is idempotent when moving to the same folder, updates counts, and returns `null` for foreign IDs.
   - `sendMessage` stores copy in `sent` (`read: true`), deletes `draftId` when provided (fails if `draftId` missing/foreign/not-a-draft), delivers into local recipient's `inbox` including `+tag` (`FR-PER-08`) and aliases.
   - `saveDraft` creates new drafts (when `draftId` omitted) and updates existing drafts in `drafts` folder (returning `null` for unknown/foreign/non-draft `draftId`, never creating implicitly).
   - `search` matches subject, sender (`from`/`fromName`), and body (`text`/`html`) across `inbox`, `sent`, `drafts`, **excludes `spam` and `trash`** (**Q4-A**), supports Arabic smart normalization (`مدرسه` ↔ `مدرسة`, `أحمد` ↔ `احمد`, diacritics stripped), and supports cursor paging.
   - Call log (`server.calls`) never contains `html`, `text`, `subject`, or raw query content.
   - `reset()` clears all webmail messages and state.
2. **`src/modules/mail/messages/message.service.test.ts`:**
   - Resolves Personal `personal_custom` temporary subdomain via `buildMailServerAddress` (`name@mailreal.eg`) and Workspace domain (`name@company.com`).
   - Conditional auto-mark-read (**Q2-A**): `getMessage` marks unread → `read: true` when `accessLevel === "full"` and `mailbox.status === "active"`, and returns `read: false` unchanged when `accessLevel === "read-only"` (`restricted`) or `mailbox.status === "disabled"`.
   - Idempotent delete-to-trash (**Q3-A**): `deleteMessage` moves to `trash` and returns updated DTO; second `deleteMessage` on already-trashed message returns `200`-ready DTO still in `trash` (never permanently deleted).
   - Draft update (**Q1-B**): `createDraft` creates in `drafts`; `updateDraft(ctx, id, input)` updates existing own draft, throws `404 MESSAGE_NOT_FOUND` on unknown/foreign/non-draft ID, never creates implicitly.
   - Daily send limit: 50 sends succeed on a trial mailbox (`dailySendLimit = 50`); 51st throws `429 DAILY_LIMIT_EXCEEDED` with `retryAfterSeconds`; concurrent sends (`Promise.all` of 60 sends against limit 50) admit strictly 50 and reject 10; pre-send `draftId` not-found and Personal test-period content rejection do **not** consume quota; transient pre-send failure releases reserved slot.
   - Personal test-period content validation (**Q5-A**): wired hook rejects short links with `422 PERSONAL_TEST_PERIOD_RESTRICTED_CONTENT` during test period; Workspace and post-test-period Personal accounts succeed.
   - Disabled mailbox: reads succeed, writes/sends throw `409 MAILBOX_NOT_ACTIVE`.
   - Unverified/degraded domain: send throws `409 DOMAIN_NOT_VERIFIED`.
   - Cross-user (same tenant) and cross-tenant message/draft isolation → `404 MESSAGE_NOT_FOUND`.
   - HTML sanitization strips `<script>` / `onerror` while preserving safe RTL HTML.
3. **`src/modules/mail/messages/message.routes.test.ts` (Supertest against full `app` + `FakeMailServer`):**
   - Full HTTP flows over all 9 endpoints:
     - `GET /api/v1/mail/folders`
     - `GET /api/v1/mail/messages?folder=inbox|starred|sent|drafts|spam|trash&cursor=&limit=`
     - `GET /api/v1/mail/messages/:id` (marks read when active/full; preserves `read: false` on `restricted` / `disabled` per **Q2-A**)
     - `PATCH /api/v1/mail/messages/:id` (`read`, `starred`, `folder` in `inbox|spam|trash`; rejects `starred`/`sent`/`drafts` → `422`, empty body → `422`, unknown field → `422` per **Q4-A**)
     - `DELETE /api/v1/mail/messages/:id` (`200` with `folder: "trash"`; second `DELETE` returns `200` idempotently without permanent deletion per **Q3-A**)
     - `POST /api/v1/mail/drafts` (`201`) & `PUT /api/v1/mail/drafts/:id` (`200`; unknown/foreign ID → `404`; body `draftId` rejected with `422`; `PUT /api/v1/mail/drafts` without `:id` → `404` per **Q1-B**)
     - `POST /api/v1/mail/messages/send` (`201`, with `draftId`, Personal test-period short-link rejection → `422 PERSONAL_TEST_PERIOD_RESTRICTED_CONTENT` per **Q5-A**, 51st message on trial → `429` + `Retry-After`)
     - `GET /api/v1/mail/search?q=` (subject, sender, body, Arabic smart match, excludes `spam` and `trash` per **Q4-A**, empty `q` → `422`)
   - Auth & §25 matrix: `401` unauthenticated, `403` viewer, `restricted` reads `200` / writes+send `403`, `suspended` / `cancelled` / `blocked` → `403`.
   - Two-account isolation: User B requesting User A's message or draft ID (`GET`, `PATCH`, `DELETE`, `PUT /drafts/:id`, `POST /send` with `draftId`) → `404`.
4. **Regression & Static Checks (Stage 2):**
   - Existing suites: `fake.mail-server.test.ts`, `fake.mail-server.append.test.ts`, `fake.mail-server.export.test.ts`, `mail.deletion.jobs.test.ts`, `viewer-isolation.routes.test.ts`.
   - `npm run check:circular` (`0` cycles).
   - `npm run typecheck`, `npm run lint`, `npx prisma validate`.

---

## 13. Documentation Deliverables (Stage 2 Only)

After explicit Stage 1 approval and Stage 2 implementation:
1. `AGENT/features/mail/webmail-messages/IMPLEMENTATION_REPORT.md` (with all mandatory sections + 4 history sections).
2. `AGENT/features/mail/webmail-messages/HANDOFF.md` (updated with verified Stage 2 facts).
3. `AGENT/PR/mail-webmail-messages.md` (10-section PR description template).
4. `AGENT/api/testing/mail-webmail-messages-api.md` (detailed endpoint reference with headers, params, bodies, responses, error codes).
5. `AGENT/project-context/API_ARCHITECTURE.md`, `EXTERNAL_INTEGRATIONS.md`, `KNOWN_LIMITATIONS_AND_RISKS.md` (concise verified entries for the new webmail endpoints and `MailServer` webmail methods).
6. `docs/postman/Mail-Real all team.postman.json` — add the 9 new webmail endpoints (validated as valid JSON; preserving all existing team requests and local changes).

---

## 14. Implementation Order and Dependencies

1. **Pre-Implementation Git Step (only after explicit Stage 1 approval + exact branch name):**
   - Verify working tree (preserve pre-existing uncommitted change in `docs/postman/Mail-Real all team.postman.json`); `git fetch origin main`; `git checkout -b <user-branch-name> origin/main`.
2. **Error Codes & Localization:**
   - Add `MESSAGE_NOT_FOUND` (404) and `INVALID_CURSOR` (422) to `error-codes.ts`, `messages.en.ts`, and `messages.ar.ts`.
3. **`MailServer` Interface & `FakeMailServer`:**
   - Extend `mail-server.interface.ts` with webmail types, `MailServerInvalidCursorError`, and the 8 methods.
   - Rename `FakeMailServer.listMessages` helper → `peekMessages` and update `fake.mail-server.append.test.ts` and `mail.deletion.jobs.test.ts`.
   - Implement the 8 webmail methods (with `spam`/`trash` exclusions per Q4-A, strict `saveDraft` update semantics per Q1-B, Arabic smart normalizer, cursor encoding, and `seedMessage` helper) in `fake.mail-server.ts`; forward in `src/integrations/mail-server/index.ts`.
   - Add & run `fake.mail-server.messages.test.ts` + existing fake mail-server tests.
4. **Webmail Messages Module (`src/modules/mail/messages/`) & Personal DI Wiring:**
   - Create `message.schemas.ts`, `daily-send-limiter.ts`, `message.repository.ts`, `message.service.ts`, `message.controller.ts`, `message.routes.ts`, and `index.ts`.
   - Mount `/folders`, `/messages`, `/drafts`, `/search` in `src/modules/mail/mail.router.ts` and export `configureMailSendContentValidator` from `src/modules/mail/index.ts`.
   - Wire `configureMailSendContentValidator` to `personalAccountService.validateTestPeriodSendContent` in `src/apps/wire-personal-deps.ts` (Q5-A).
5. **Automated Tests & Verification:**
   - Add `message.service.test.ts`, `message.routes.test.ts`, and update `viewer-isolation.routes.test.ts`.
   - Run targeted Jest suites, `npm run check:circular`, `npm run typecheck`, `npm run lint`, and `npx prisma validate`.
6. **Documentation & Postman Collection:**
   - Update `docs/postman/Mail-Real all team.postman.json` and validate JSON.
   - Write `AGENT/api/testing/mail-webmail-messages-api.md`, `AGENT/PR/mail-webmail-messages.md`, `AGENT/features/mail/webmail-messages/IMPLEMENTATION_REPORT.md`, `HANDOFF.md`, and update `AGENT/project-context/` docs.
7. **Stop before any Git commit/push** and present the Stage 2 report.

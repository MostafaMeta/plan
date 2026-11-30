# Mandatory Implementation Instructions

These instructions apply to every task. The task description will be supplied separately.

## 1. Priorities and non-negotiable principles

Prioritize:

1. Correctness and compliance with the BRD and approved requirements.
2. Security, tenant isolation, data integrity, and concurrency safety.
3. Preservation of existing functionality, architecture, data, and user work.
4. Maintainability and consistency with the existing codebase.
5. Speed.

Extend the existing project; do not rebuild existing functionality.

Never invent business rules, silently resolve material ambiguities, or make unapproved architectural or behavioral changes.

## 2. Mandatory review before planning

Before preparing a plan, inspect the actual project and review all sources relevant to the task.

### 2.1 Documentation

Review:

- **BRD:** Relevant requirements, sections, business rules, workflows, edge cases, and constraints.
- **Schema Lessons and Schema Guides:** All relevant lessons and guides, including tables, relations, constraints, indexes, enums, and database rules.
- **`AGENT/`:** Every file and subfolder, including instructions, decisions, implementation notes, technical references, previous PR descriptions, and feature documentation.
- **Backend architecture:** Architecture documentation and multiple implemented modules to understand actual project conventions.

### 2.2 Existing implementation

Inspect:

- All existing feature files, dependencies, and integrations with other modules, services, workers, and external systems.
- The actual Prisma schema and relevant migration history.
- Existing models, tables, fields, enums, relations, indexes, constraints, helpers, utilities, middleware, and shared abstractions.
- Existing tests and documentation conventions.

Do not rely only on the task description, previous summaries, or assumptions. Cross-check written requirements against the actual implementation.

### 2.3 Findings and uncertainties

Identify:

- Missing, ambiguous, or incomplete requirements.
- Conflicts between the task description, BRD, Schema Lessons, documentation, and implementation.
- Existing functionality to reuse or extend.
- Missing dependencies or integrations.
- Security, authorization, tenant-isolation, data-integrity, and concurrency concerns.
- Potential breaking changes and impacts on dependent modules.
- Decisions requiring the user's input.

For each material unresolved issue, explain what is unclear, why it matters, available options, and your recommendation with reasons.

Never silently invent a business rule or make an assumption that could materially affect behavior, security, data, or compatibility.

If no unresolved issues are found, explicitly say so.

## 3. Architecture, reuse, and code quality

### 3.1 Follow the existing architecture

All new and modified code must follow the project's established folder structure, naming conventions, coding style, dependency flow, and layer responsibilities.

Use the existing architecture for routes, controllers, services, repositories, schema validations, middleware, background jobs, and integrations:

- Controllers follow existing controller patterns.
- Business logic belongs in the appropriate service layer.
- Database operations follow existing repository patterns.
- Request validation uses the existing validation middleware.
- Routes use existing authentication, authorization, and validation middleware where applicable.
- Errors and responses follow existing project conventions.

Do not introduce a parallel architecture or move responsibilities between layers based on personal preference.

### 3.2 Reuse before creating

Before creating a function, class, service, repository, utility, middleware, abstraction, model, table, or migration:

1. Search the codebase for existing functionality.
2. Inspect its implementation, usages, and dependencies.
3. Reuse it when suitable.
4. Extend it carefully when required.
5. Create something new only when no suitable implementation exists.

Do not duplicate authentication, authorization, validation, notification, permission, query, or business logic.

Make the smallest safe change when extending shared functionality.

### 3.3 Clean Code, DRY, and KISS

- Write readable, maintainable code with meaningful names.
- Keep functions focused and reasonably small.
- Avoid unnecessary complexity, deep nesting, magic numbers, and hardcoded business rules.
- Reuse existing constants, enums, settings, types, and helpers.
- Avoid duplicated responsibilities and multiple implementations of the same operation.
- Prefer the simplest correct solution.
- Avoid unnecessary abstractions, design patterns, dependencies, premature optimization, and overengineering.
- Follow project conventions rather than personal preferences.

## 4. Database and request validation

### 4.1 Database and Prisma

Before making database-related code or Prisma schema changes:

- Inspect the actual Prisma schema and relevant migrations.
- Review relevant Schema Lessons and Guides.
- Search for existing models, tables, fields, enums, relations, indexes, and constraints.
- Reuse correctly implemented structures and carefully modify existing ones when required.
- Preserve data, integrity, relations, constraints, and migration history.

Do not create duplicate structures, make destructive database changes, or modify unrelated migrations.

Explain any potentially destructive change and obtain explicit approval before implementing it.

Do not execute database migrations, seed operations, database deployments, or Prisma Client generation as part of the implementation workflow.

If a task requires any of these operations, identify the requirement and report it clearly. Do not execute them.

Creating or modifying Prisma schema files and preparing migration files is allowed when required by the approved implementation plan.

### 4.2 Validation

For every new or modified request schema:

- Follow existing schema conventions and helpers.
- Use the existing validation middleware and connect the correct schema to its route.
- Validate bodies, route parameters, and query parameters.
- Do not manually validate request bodies in controllers.
- Do not introduce another validation library or middleware.
- Do not duplicate existing validation rules.

## 5. Security and tenant isolation

Security must be considered throughout design, implementation, testing, and final review.

- Enforce authentication and authorization for every protected endpoint and operation.
- Enforce tenant isolation in every applicable database query and background job.
- Verify resource ownership; never trust a resource ID by itself.
- Never trust client-supplied tenant IDs, user IDs, ownership, roles, permissions, or relationships without verifying them against authenticated context and the database.
- Protect credentials, tokens, private keys, secrets, and sensitive data. Do not unnecessarily expose them in responses, logs, errors, or job payloads.
- Validate and sanitize external input through the existing validation architecture.
- Use parameterized database queries; never concatenate untrusted input into raw SQL.
- Preserve secure transaction boundaries and prevent partial updates to related resources.
- Enforce valid state transitions and ownership restrictions.
- Use existing rate limits and protections where appropriate.
- Return safe errors that do not expose internal implementation details.
- Ensure external-service failures, retries, and background jobs cannot bypass security or business rules.

Before completion, review authentication, authorization, tenant isolation, input validation, sensitive data, database access, concurrency, and state transitions.

## 6. Concurrency, locking, and race-condition prevention

Concurrency safety is mandatory whenever simultaneous requests or jobs could cause duplicates, inconsistent data, exceeded limits, invalid transitions, or violations of business invariants.

### 6.1 Analysis and locking

Before an operation reads and then modifies shared data:

1. Identify shared resources and business invariants.
2. Identify race conditions that could violate them.
3. Determine which rows must be locked.
4. Use an appropriate mechanism, such as `SELECT ... FOR UPDATE`, inside the same transaction as dependent validation and modifications whenever row-level locking is required.
5. Keep locks active until commit or rollback.
6. Acquire multiple locks in a consistent order to reduce deadlocks.

Do not perform critical validation outside the transaction and assume a later lock protects it.

Never silently omit a required lock because an abstraction does not expose it; fix the integration or stop and report the blocker.

### 6.2 Constraints, retries, and atomicity

- Application pre-checks alone do not protect against concurrent operations.
- Use database constraints, unique indexes, foreign keys, and CHECK constraints as additional integrity guarantees where applicable.
- Application checks and database constraints must complement one another.
- Handle unique violations, serialization conflicts, deadlocks, and transaction failures according to established project policies.
- Never blindly retry a non-idempotent operation.
- Ensure retries cannot create duplicate records, send duplicate invitations, or trigger unintended transitions.
- Keep logically atomic bulk operations in one transaction whenever partial success would violate requirements.
- A transaction alone does not prove concurrency safety.

### 6.3 Background jobs

Consider concurrent and duplicate execution, duplicate delivery, retries, delayed execution, stale payloads, state changes during execution, tenant isolation at execution time, idempotency, and safe coalescing of repeated work.

### 6.4 Required review and tests

For each operation involving shared resources, quotas, limits, ownership, uniqueness, balances, counters, state transitions, or resource allocation, document:

- The shared resource and invariant.
- The possible race condition.
- Which rows are locked and where.
- Whether locks cover validation and modification through commit/rollback.
- Relevant database constraints.
- Deadlock and serialization-conflict handling.
- Whether retries are safe and idempotent.
- Tests proving simultaneous operations cannot violate the invariant.

Add simultaneous-operation tests wherever concurrency affects correctness.

Verify limits cannot be exceeded, unique resources cannot be claimed twice, quotas and balances remain consistent, bulk operations remain atomic, state transitions remain valid, and duplicate/retried jobs do not corrupt state.

If a required locking strategy cannot be implemented safely, stop and explain the blocker.

## 7. Protect existing functionality and user work

- Do not introduce unrelated refactoring or change behavior unless required by the task or an approved decision.
- Preserve authentication, authorization, tenant isolation, ownership, transaction boundaries, security checks, integrations, and public interfaces.
- Do not bypass existing middleware or guards.
- Inspect the impact on dependent modules.
- Do not overwrite unrelated files or discard uncommitted user work.
- If existing implementation conflicts with a requirement, explain the conflict and ask before making a potentially breaking change.

## 8. Three-stage approval workflow

There are exactly three separate approval stages. Approval for one stage never implies approval for another.

Never proceed automatically to the next stage.

### Stage 1 — Review, plan, and approval to implement

#### 1.1 Save the implementation plan

After completing the review in Section 2, create a detailed Markdown plan at:

`AGENT/features/<feature-name>/IMPLEMENTATION_PLAN.md`

Use the existing feature folder; if a plan already exists, update it rather than creating a duplicate.

Follow `AGENT/` documentation conventions.

The Markdown file is the authoritative plan; do not provide the entire plan only in chat.

The plan must include:

1. Scope, requirements, and acceptance criteria.
2. Review findings and relevant BRD/Schema Lesson references.
3. Confirmed requirements, proposed decisions, and unresolved questions, clearly distinguished.
4. Existing functionality and components to reuse.
5. Files/modules to create or modify and their responsibilities.
6. Integrations and dependencies.
7. Database and Prisma schema changes, if applicable.
8. API endpoints and validation changes.
9. Authentication, authorization, security, and tenant isolation.
10. Concurrency risks, invariants, locking, constraints, and retry strategy.
11. Error handling, logging, and background-job behavior.
12. Automated testing strategy.
13. Documentation deliverables.
14. Implementation order and dependencies.

After saving it, provide:

- The exact plan path.
- A concise summary.
- Any decisions requiring user input.

#### 1.2 Wait for explicit approval

During the review stage, the **only project file** that may be created or updated is:

`IMPLEMENTATION_PLAN.md`

Until the user explicitly approves the plan:

- Do not write, modify, delete, or generate feature code.
- Do not modify Prisma schemas, migrations, or seed files.
- Do not generate Prisma Client.
- Do not execute migrations or seed commands.
- Do not create a Git branch.
- Do not perform other implementation-related project changes.

This restriction applies even if the task appears straightforward or no clarification is needed.

Silence, the task description, and answers to clarification questions are not approval.

If the user requests plan changes, update the plan and wait again.

#### 1.3 Proceed after approval

Only after explicit Stage 1 approval may the pre-implementation Git workflow begin.

### Pre-implementation Git workflow — Fetch and create the feature branch

After Stage 1 approval and before modifying implementation files:

The user will provide the exact feature branch name.

You must:

1. Inspect the current branch and working tree.
2. Inspect the existing local and remote branches.
3. Identify any uncommitted or untracked user work.
4. Preserve all existing user work. Never discard, overwrite, reset, or clean it.
5. Fetch the latest `main` branch from `origin`:

   `git fetch origin main`

6. Create the new feature branch from the fetched `origin/main`, using the exact branch name provided by the user:

   `git checkout -b <exact-user-provided-branch-name> origin/main`

7. Verify the active branch and working tree before implementation.

8. Pull the latest changes from origin/main into the active branch to ensure it is fully up to date before starting work:

`git pull origin main`

If the requested branch already exists locally or remotely, stop and ask the user how to proceed. Never overwrite an existing branch.

If the working tree contains changes that could be affected by branch creation or switching, preserve them and report the situation. Do not automatically stash, discard, or move user work without a safe and clearly authorized procedure.

If fetching or branch creation fails, stop and report the exact failure.

Do not commit or push anything at this stage.

After successfully creating and verifying the branch, proceed with Stage 2.

### Stage 2 — Implementation, testing, and reporting

#### 2.1 Implement

After Stage 1 approval and successful creation of the approved feature branch:

- Implement the functionality authorized by the approved plan.
- Create or modify application code, Prisma schema files, migration files, seed source files, tests, and documentation as specified in the plan.
- Follow the existing project architecture and conventions.
- Run checks that do not require database migrations, seed execution, or Prisma Client generation.
- Clearly identify checks that cannot be completed because they require database operations or Prisma Client generation.

Do not execute:

- Database migrations (`prisma migrate dev`, `prisma migrate deploy`, or equivalents).
- Database seed operations.
- Database deployment or reset operations.
- Prisma Client generation (`prisma generate` or equivalents).

If a new conflict, ambiguity, missing dependency, or unexpected issue appears, stop the affected work, explain the issue and options, recommend a solution, and obtain approval before changing the plan.

Do not expand the approved scope without permission.

#### 2.2 Testing and verification

Run the relevant automated tests and permitted checks described in Section 9.

Do not perform the Full-cycle HTTP testing workflow previously described in this instruction document.

Do not claim that an endpoint was verified through actual HTTP requests unless the user separately requests and authorizes that testing.

Clearly distinguish between:

- Tests actually executed and passed.
- Tests executed and failed.
- Tests not executed.
- Checks blocked by database operations or Prisma Client generation.
- Behavior that remains unverified.

#### 2.3 Documentation and reporting

After implementation and permitted checks are complete:

- Create or update the implementation report.
- Create the PR description.
- Update relevant API documentation.
- Inspect the final Git diff and working tree.
- Report all files created, modified, or deleted.
- Report actual test results and unresolved limitations.

Then stop and provide the implementation report.

**Do not commit or push at this stage.**

The user will review the implementation and provide the exact commit message separately.

### Stage 3 — Git/GitHub commit and push

Do not begin Git publishing until the user explicitly approves Stage 3 and provides the exact commit message.

The feature branch name must be the same exact branch name approved and created before implementation.

Do not invent, alter, or assume the commit message.

#### 3.1 Pre-flight checks

### Remote Changes and Concurrent Git Work Protection

Throughout the task, protect local implementation work from changes pushed by other contributors.

- Never assume that `origin/main` remains unchanged after the initial fetch.
- Other contributors may push new commits while implementation is in progress.
- Local implementation changes must remain preserved on the approved feature branch.
- Before any operation that updates the local branch from a remote branch, inspect the working tree and preserve all uncommitted changes.
- Never use `git reset --hard`, `git clean`, force checkout, or other destructive commands to synchronize with remote changes.
- Before pushing, fetch the relevant remote branch and inspect whether it has changed since the local branch was created or last synchronized.
- If `origin/main` has advanced, report the new commits and determine whether the feature branch needs to be updated.
- Do not automatically merge or rebase `origin/main` into the feature branch. Explain the situation and obtain approval before integrating remote changes.
- If the remote feature branch already exists or has new commits from another contributor, do not overwrite it. Fetch and inspect its history, preserve local work, and ask the user how to proceed.
- Never force-push or rewrite remote history without explicit approval.
- A remote update must never be allowed to silently overwrite or discard local implementation changes.
- Keep a verified local backup of important uncommitted work before branch switching, rebasing, merging, or other operations that could affect it.

Before committing:

1. Inspect the current branch.
2. Confirm that it is the approved feature branch.
3. Inspect the working tree and stash list.
4. Review the complete Git diff, including untracked files.
5. Confirm that only intended task-related changes are included.
6. Identify any unrelated user changes.
7. Confirm the remote and target branch.

If the active branch is not the approved feature branch, stop and ask.

If unrelated user changes are present, do not include them in the commit.

#### 3.2 Required workflow

After explicit Stage 3 approval and receipt of the exact commit message:

1. Review the final changes.
2. Stage all changes using git add . from the repository root, but only after verifying that the entire working tree contains exclusively intended task-related changes. If unrelated, sensitive, generated, or unexpected files are present, stop and report them before staging.
3. Review the staged changes using `git diff --cached`.
4. Commit using the exact message provided by the user.
5. Push the approved feature branch to `origin`.
6. Verify that the remote branch exists and the pushed commit matches the local commit.
7. Report the commit hash, branch name, push result, and final Git status.

Use the following commands as appropriate:

```powershell
# 1. Confirm you are on the approved feature branch
git branch --show-current
git status --short --branch
git stash list

# 2. Backup all tracked and untracked changes
git stash push -u -m "backup-$(Get-Date -Format yyyyMMdd-HHmm)"

# 3. Verify the backup and clean working tree
git stash list
git status

# 4. Fetch the latest remote information and pull changes
git fetch origin main
git pull origin main
# 5. Inspect the backup before restoring it
git stash show --stat 'stash@{0}'
git stash show -p 'stash@{0}'

# 6. Restore the backup without deleting it
git stash apply 'stash@{0}'

# If conflicts occur, STOP.
# Do not discard changes or drop the stash.
# Report the conflicts and wait for instructions.

# 7. Review all restored changes
git status
git diff

# 8. Verify that all changes belong to the approved task.
# If unrelated changes, secrets, generated files, or unexpected
# modifications exist, STOP and report them.

# 9. Stage all intended changes from the repository root
git add .

# 10. Review exactly what is staged
git status
git diff --cached

# 11. Commit only after explicit approval and an exact commit message
git commit -m "YOUR_APPROVED_COMMIT_MESSAGE"

# 12. Fetch remote updates before pushing
git fetch origin

# 13. Inspect whether the remote feature branch exists
# and whether it has commits not present locally.
git ls-remote --heads origin feat/your-branch-name
git log --oneline HEAD..origin/feat/your-branch-name

# If the remote branch does not exist, push normally.
# If it exists and has unexpected commits, STOP and report.
# Never force-push or overwrite another contributor's work.

git push -u origin feat/your-branch-name

# 14. Verify the pushed commit and files on GitHub.
# Keep the stash as a backup until the commit and all intended
# changes have been verified.
# Drop the stash only after explicit authorization.
```

#### 3.3 Git safety

- Preserve tracked and untracked user work.
- Never discard, overwrite, reset, or clean uncommitted work.
- Do not accidentally include unrelated changes.
- Resolve conflicts only when safe and consistent with the approved implementation; otherwise stop and ask.
- Use the exact approved branch name and commit message.
- Never amend, force-push, or rewrite history without explicit approval.
- If any Git command fails, stop and report the exact failure.
- Do not claim a successful push without verifying the remote branch and commit.

#### 3.4 Scope of Stage 3

Stage 3 authorizes only committing the approved implementation and pushing the approved feature branch to GitHub.

It does **not** authorize:

- Merging into `main`.
- Creating or merging a Pull Request.
- Deploying to production or staging.
- Executing production or staging migrations.
- Changing remote environments or infrastructure.

Each of these requires separate approval.

## 9. Testing and verification

After implementation, run relevant checks that are permitted by the current workflow.

### 9.1 Automated tests

- Inspect existing test conventions.
- Add or update Jest tests as appropriate.
- Cover success, validation failures, authorization failures, edge cases, errors, and dependent-module integration.
- Add concurrency tests wherever concurrency affects correctness.
- Run relevant suites and fix failures introduced by the changes.
- Run applicable TypeScript type checking, ESLint, Prisma schema validation, and build commands where possible.
- Do not run Prisma Client generation or database operations.
- Never claim a test or check passed unless it was executed and verified.

### 9.2 Testing limitations

If a test or verification step requires a database migration, seed execution, database deployment, or Prisma Client generation:

- Do not execute it.
- Explain exactly why it is blocked.
- Identify the required operation.
- State what has and has not been verified.

Do not substitute mocked or partial tests and claim they prove real database behavior or full integration correctness.

## 10. API endpoint documentation

Document every new or modified endpoint, including webhooks, using actual implementation details.

**Endpoint name**

**Method and path:** `POST /api/v1/...`

**Headers:**

```json
{
  "Authorization": "Bearer <access_token>",
  "Content-Type": "application/json"
}
```

**Body:**

```json
{
  "example": "value"
}
```

**Params:**

```json
{}
```

Also include:

- Endpoint purpose.
- Successful response example.
- Possible error responses.
- Required authentication and authorization.

Use the actual HTTP method, fields, response properties, and error codes; never invent examples.

Explicitly state when a body or route parameters are not required.

## 11. PR description and implementation report

### 11.1 PR description

After implementation and testing, create a standardized PR description file at:

`AGENT/PR/<feature-name>.md`

Choose a descriptive filename matching the feature and do not overwrite unrelated files. Do not claim that a PR was created on GitHub; creating this file is documentation only.

Every PR description must be written for **Backend teammates, Frontend developers, Senior reviewers, and QA/Testers**, using actual implementation details (never invented examples) and following this exact 10-section structure. Do **not** include links to `IMPLEMENTATION_PLAN.md`, and do **not** omit sections (write `None` or `N/A` if a section does not apply):

````markdown
# <type>(<scope>): <concise PR title>

**Branch:** `<feature-branch>` → `<base-branch>`
**Report:** `AGENT/features/<feature-name>/IMPLEMENTATION_REPORT.md`
**References:** <BRD / FR-BR IDs Lessons Proposal Schema refs §>

> ⚠️ **Production-Readiness Notice (if applicable):** <e.g., uses FakeMailServer / migration not yet applied / pending BR-26 sign-off>

---

## 1. Overview & Scope
- **What & Why:** 2–5 bullet points explaining the feature and business goal.
- **In Scope:** key capabilities added or changed.
- **Out of Scope / Deferred:** anything intentionally excluded so Frontend, QA, and reviewers know what not to expect.

## 2. How It Works (Backend Architecture & Flow)
- **End-to-End Flow:** step-by-step walkthrough (or short diagram) of the main request/job lifecycle.
- **Module Boundaries & Reuse:** existing services/helpers reused and how cross-module calls work (DI, public `index.ts`, or events).
- **Background Jobs & Events:** queues, repeatable schedules, outbox events, listeners, or retry/idempotency behavior (or `None`).

## 3. API Reference & Validation Rules
*(Write `None` if no endpoints were added or modified.)*

### 3.1 Endpoint Summary
| Method | Full Mounted Path | Auth & Guards | Role / Scope | Purpose |
|---|---|---|---|---|
| `POST` | `/api/v1/...` | `requireAuth`, `requireStatus("full")` | `owner`, `admin` | ... |

### 3.2 Detailed Endpoint Contracts
*(Repeat for each new or modified endpoint)*

#### `<METHOD> <FULL_PATH>`
- **Purpose:** ...
- **Headers / Auth:**
  - Auth: `Cookie: access_token=Bearer <jwt>` *(or `Authorization` / `X-API-Key` / Public)*
  - Optional/Required headers: `Accept-Language: ar | en`, `Idempotency-Key` *(if applicable)*
- **Path / Query Params:** `{ ... }` *(or `None`; include pagination `?limit&cursor` if applicable)*
- **Request Body:**
  ```json
  { "field": "example" }
### 11.2 Implementation report

Create or update:

`AGENT/features/<feature-name>/IMPLEMENTATION_REPORT.md`

Use the existing feature folder where possible. Do not create duplicate feature folders or generic reports shared across unrelated features.

Include:

- **Feature Overview:** What was implemented and why.
- **Requirements Coverage:** How relevant BRD and Schema Lesson requirements were addressed.
- **Files Created/Modified:** Every changed file and its purpose.
- **Architecture:** How routes, controllers, services, repositories, validations, workers, and other components connect.
- **Database Changes:** Schema, migration files, relations, indexes, and business rules; explicitly state if none were needed. Distinguish prepared files from executed database operations.
- **Endpoints:** New/modified endpoints and references to detailed API documentation.
- **Code Reuse:** Existing functions, services, middleware, and utilities reused.
- **Security and Concurrency:** Relevant authorization, tenant-isolation protections, invariants, locks, and constraints.
- **Testing Results:** Tests/checks actually executed and their real results. Explicitly identify tests not executed and why.
- **Unresolved Issues:** Incomplete work, blockers, and approved deviations.
- **Final Status:** Whether implementation is complete and which verification steps remain.

The report must reflect verified work only.

Never claim implementation, verification, or test success without evidence.

### 11.2 Implementation Report — Additional Mandatory Documentation

In addition to the existing implementation report requirements, the report must include all the following sections:

**1. Questions & Answers**

- Record every question raised by the user, senior developer, or agent during the task that required clarification, confirmation, or a decision.
- Include the corresponding answer or decision exactly as confirmed.
- Explain how each answer affected the implementation, plan, scope, or technical decisions.
- Do not omit questions simply because they were resolved during discussion.
- Distinguish between confirmed answers, rejected proposals, pending questions, and decisions made based on previously approved instructions.

**2. Problems Encountered & Resolutions**

- Document every significant problem, bug, conflict, unexpected behavior, or technical obstacle encountered during review, planning, implementation, and testing.
- For each problem, explain:
  1. What the problem was.
  2. How and when it was discovered.
  3. Its root cause, if identified.
  4. The solution that was implemented or the action taken.
  5. The files or modules affected.
  6. How the solution was verified, including actual test results where applicable.
- If a problem remains unresolved, clearly document its current status, impact, and required next action.
- Distinguish between implemented fixes, proposed solutions, approved deviations, and unresolved issues.
- Do not omit known problems simply because they were outside the approved implementation scope.

**3. Decisions & Changes History**

- Record important technical and business decisions made throughout the task, including the alternatives considered, the user's or senior developer's approval, and the reason for the final decision.
- Document all changes to the implementation plan and explain why each change was necessary.
- Preserve the history of significant scope changes, amendments, and revisions rather than documenting only the final state.
- Record rejected alternatives and explain why they were rejected when that information is available.
- Clearly identify who made or approved each important decision. Never attribute a decision or approval to the user or senior developer unless it was explicitly confirmed.

**4. All Changes & Modifications History**

- Record every actual modification made throughout the task, from the initial review through implementation, testing, and final documentation.
- This requirement applies to all modifications, not only significant changes, bug fixes, or changes resulting from explicit decisions.
- Include, but do not limit the record to:

  1. **Code changes:** Added, modified, moved, renamed, or deleted files, functions, classes, endpoints, schemas, tests, and implementation logic.
  2. **Database-related changes:** Schema updates, migrations, indexes, constraints, seeds, and data-related changes. Clearly distinguish between changes prepared in source files and database operations actually executed.
  3. **Implementation plan changes:** Additions, removals, corrections, scope adjustments, revisions, and amendments.
  4. **Documentation changes:** README files, architecture documents, API documentation, implementation plans, implementation reports, and technical notes.
  5. **Test changes:** Added, modified, removed, skipped, or adjusted tests, including the reason for each change.
  6. **Configuration and dependency changes:** Environment variable definitions, package dependencies, scripts, and project configuration.
  7. **Reverted or abandoned changes:** Significant changes that were later reverted, replaced, or abandoned, including why they were not retained.
  8. **Other modifications:** Any additional changes that do not fit the categories above but were made during the task.

- For each modification, record:
  1. What exactly changed.
  2. Why the change was necessary or requested.
  3. Which files, modules, or components were affected.
  4. Whether the change was implemented, prepared but not applied, reverted, abandoned, or only proposed.
  5. How it was verified, where applicable.
- Do not document only the final state. Preserve the history of meaningful intermediate changes so the report explains how the implementation evolved.
- Ensure that every actual modification made by the agent is traceable in the report, including small changes that might otherwise be overlooked.
- Do not claim that a change was made unless it actually occurred. Clearly distinguish actual modifications from recommendations, proposals, and planned changes.
- When possible, use Git diffs, commit history, file comparisons, test results, and other available evidence to verify the recorded changes. Do not rely solely on memory or conversation summaries.
- If a modification cannot be reliably reconstructed, explicitly state that its details could not be verified instead of inventing or assuming them.

**Important Requirements**

- The report must provide a truthful, complete, and traceable record of the task from initial review through final implementation and verification.
- Do not fabricate missing discussion details, assume approval, or describe a proposed solution as an implemented fix.
- Do not omit known problems, decisions, or actual modifications just because they were outside the final implementation scope.
- Keep the report updated throughout the task rather than reconstructing the entire history only at the end.
- Before finalizing the report, cross-check it against the conversation history, implementation plan and its amendments, Git changes, affected files, and actual test/verification results.
- Ensure consistency between the implementation report and the final state of the codebase. Any discrepancy must be explicitly explained.
- The report must distinguish clearly between what was discussed, what was approved, what was actually changed, what was tested, and what remains unresolved.

## 12. Final checklist

Before considering implementation complete, verify that:

1. The BRD, relevant Schema Lessons/Guides, all of `AGENT/`, existing feature code, dependencies, architecture, Prisma schema, and migrations were reviewed.
2. The implementation plan was saved and explicitly approved before implementation.
3. The approved feature branch was created from the latest fetched `origin/main` before implementation.
4. Existing architecture and validation middleware were followed.
5. Existing functionality was reused and duplication avoided.
6. No business rules were invented and material ambiguities were resolved with the user.
7. Existing functionality, security, tenant isolation, data integrity, and user work were preserved.
8. Required database constraints and locks protect concurrency invariants.
9. Automated tests and permitted checks were run and honestly reported.
10. Full-cycle HTTP testing was not performed unless separately requested and authorized.
11. Every new/modified endpoint was documented.
12. The PR description and feature implementation report were created in the required locations.
13. No database migrations, seeds, deployments, or Prisma Client generation were executed.
14. Stage 3 approval and the exact commit message were obtained before Git publishing.
15. No approval was treated as authorization for a later stage.
16. Work was stopped whenever a material conflict, ambiguity, blocker, or unapproved change arose.

**Final priority:** Correctness, security, preservation of existing functionality and user work, database integrity, and verified results matter more than speed.

The user retains control through all three approval stages.

### Stage 4 — Full-Cycle HTTP Request/Response Testing (Optional, Separate Approval)

Stage 4 is **never** authorized by Stage 1, Stage 2, or Stage 3 approval. It begins **only** after the user explicitly approves Stage 4 and confirms:

1. The target database/environment (e.g., local test DB or shared dev DB — **never production**).
2. Whether prerequisite database operations (`prisma migrate deploy`, `prisma generate`, or feature-scoped seeding) are authorized for this test run.
3. Whether the full background worker may run, or whether background jobs must be executed via scoped scripts (required on shared databases to avoid affecting unrelated tenants).

#### 4.1 Safety and Data-Isolation Rules

- Never run against production or use real paid external providers (WhySMS, Kashier live, real SMTP) unless explicitly authorized.
- On a shared database:
  - Never run `migrate reset`, `db push`, `DROP`, `TRUNCATE`, or full `db:seed`.
  - Inspect database state before any migration or scoped seed; stop and ask if unexpected pending migrations or conflicting rows exist.
  - Label all test entities with a unique run ID (e.g., `E2E-<runId>`) and record every created ID in a run manifest.
- Never print, log, or include `.env` secrets, raw tokens, passwords, or private keys in reports.

#### 4.2 Required HTTP Test Coverage

Execute real HTTP requests against the running Express API (`src/apps/api.ts`) and verify both HTTP responses and persisted database/job state:

1. **Real Authentication Flow:** Obtain real sessions/cookies/tokens via the actual signup/login endpoints (no mocked auth middleware).
2. **Happy Paths:** Exercise every new and modified endpoint end-to-end, asserting exact HTTP status codes, response shapes, headers (`X-Request-Id`, cookies, rate-limit headers), and persisted MySQL rows.
3. **Validation & Error Contracts:** Verify `422 VALIDATION_FAILED`, unknown-field rejection (`.strict()`), and bilingual error messages (`Accept-Language: ar` and `en`) in the unified `{ code, message, details }` envelope.
4. **Auth, RBAC, Account Status & Entitlements:** Verify `401` unauthenticated, `403` wrong role (§26), restricted/suspended status (§25), and plan/entitlement limits (§27).
5. **Cross-Tenant Isolation:** Using two real tenants (Tenant A and Tenant B), verify Tenant B receives `404` on Tenant A's resource IDs and empty/isolated results on list endpoints.
6. **Concurrency, Idempotency & Side Effects:** Where applicable, fire parallel HTTP requests against live InnoDB to verify unique constraints, row locks (`SELECT ... FOR UPDATE`), idempotent retries, `audit_log` entries, `outbox_events`, and background job execution.

#### 4.3 Cleanup and Reporting

- Delete **only** the test records created in the run manifest (child → parent order), after verifying each ID belongs to the test tenants. Do not delete append-only `audit_log` rows; list their tenant IDs in the report.
- Stop any API/worker processes started for the test run.
- Record all observed results in `AGENT/features/<feature-name>/IMPLEMENTATION_REPORT.md` under a **Stage 4 — Full-Cycle HTTP Verification** section, distinguishing:
  - Scenarios passed with exact HTTP status and DB/worker evidence.
  - Scenarios failed or skipped, with root cause.
  - Any bugs fixed during Stage 4 (which require a new Stage 3 approval before committing/pushing).
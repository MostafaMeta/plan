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

Do not execute database migrations, seed operations, database deployments, database resets, or Prisma Client generation during Stage 1 or Stage 2.

If a task requires any of these operations, identify the requirement and report it clearly. Do not execute them during Stage 1 or Stage 2.

Operations that require database access, Prisma Client generation, database deployment, or controlled test-data preparation may be performed only through a separately approved Pre-PR Verification Gate or the separately approved Stage 4 workflow, and only within the exact scope and environment explicitly authorized by the user.

Approval of the implementation plan, Stage 2, Stage 3, or another operation does not authorize these database operations.

Before executing any such operation, verify that:
- The exact target environment, database host, port, database/schema, and relevant connection configuration are identified.
- The exact operation and its potential impact are explicitly authorized.
- The target is not production.
- Any destructive operation has an explicitly approved data scope and cleanup strategy.
- Appropriate database and Redis safety guards remain enabled and enforce the approved targets.

Never interpret approval for one database, environment, feature, or test run as blanket authorization for another.

Creating or modifying Prisma schema files and preparing migration files is allowed when required by the approved implementation plan. Preparing a migration file does not authorize applying it.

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

The core implementation workflow consists of three separate approval stages:

1. Stage 1 — Review, plan, and approval to implement.
2. Stage 2 — Implementation, testing, and reporting.
3. Stage 3 — Git/GitHub commit and push.

In addition, two separately controlled verification workflows may be authorized when required:

- Pre-PR Verification Gate — A separate verification gate, normally performed after Stage 2 and before Stage 3, for checks that require database operations, Prisma Client generation, or an explicitly authorized real test environment.
- Stage 4 — Full-Cycle HTTP Request/Response Testing — An optional, separately approved end-to-end HTTP testing workflow.

These verification workflows are not additional implementation approval stages and do not automatically authorize one another.

Approval for one stage, gate, operation, environment, or test run never implies approval for another.

Never proceed automatically to another stage or verification workflow.

The user retains control over all approvals, operations, environments, and scope changes.

### Cross-Agent Continuity & Context Recovery — Mandatory

This workflow is independent of any specific AI model, coding agent, IDE, or execution tool. The user may change tools or agents at any point without changing these instructions.

Every agent starting or continuing a task MUST recover the task context from the project files and verify the actual repository state before taking action.

#### A. Mandatory Context Recovery

Before performing any task-related work:

1. Read the complete `AGENT/TASK_INSTRUCTIONS.md` and follow its latest version.
2. Identify the exact feature folder under `AGENT/features/<feature-name>/`.
3. Read all available task-specific documents relevant to the current stage, including:
   - `IMPLEMENTATION_PLAN.md`
   - `IMPLEMENTATION_REPORT.md`
   - `HANDOFF.md`
   - `REVIEW_REPORT.md`, if available
   - Relevant decisions, amendments, technical notes, and supporting documentation.
4. Review the actual BRD, Schema Lessons/Guides, architecture documentation, and source files required for the current task, following Section 2.
5. Recover all previously confirmed decisions, rejected proposals, pending questions, approved scope changes, blockers, and explicit user approvals.
6. Inspect the actual Git state:
   - Current branch and HEAD commit.
   - Working-tree status.
   - Tracked and untracked changes.
   - Relevant diffs and recent commits.
   - Existing stashes when relevant.
7. Compare the actual repository state with the latest implementation report and handoff document.

Do not assume that a previous agent's report accurately reflects the current codebase or Git state. Verify important claims against available source files, Git evidence, command output, and test results.

#### B. Context Conflict and Recovery Rules

If task documents, reports, handoff notes, Git state, or actual implementation contradict one another:

- Do not silently choose one version.
- Identify the exact conflict and its impact.
- Determine which facts can be verified from the repository and available evidence.
- Preserve previously confirmed user decisions unless the user explicitly changes them.
- Stop any affected work when the conflict could change business behavior, security, data integrity, scope, or approval boundaries.
- Explain the conflict and request the user's decision when necessary.

Never treat a previous agent's statement that an operation was approved as sufficient evidence if the approval scope cannot be established.

#### C. No Repeated Work or Unauthorized Continuation

- Do not repeat completed work without a verified reason.
- Do not assume that an incomplete or undocumented step was completed.
- Do not continue from a previous agent's proposed next step unless it is allowed by the current approval workflow.
- Never infer approval for a later stage, database operation, destructive action, commit, push, merge, deployment, or test environment.
- If the available handoff information is incomplete, recover what can be verified and ask the user about material missing information before proceeding.

#### D. Tool and Agent Independence

These instructions apply equally to every current or future agent, model, IDE, automation, or coding tool.

Do not hardcode or assume the identity, vendor, model, or capabilities of the agent performing a task.

Each agent is responsible for following the same project instructions, recovering context, verifying previous work, respecting approval boundaries, and documenting its own actions.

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

The feature's `HANDOFF.md` is the only additional file that may be created or updated during Stage 1, and only when required by Section 8's handoff rules.

Its contents must be limited to task continuity, verified workflow state, confirmed decisions, approval boundaries, and the next permitted action. It must not contain implementation changes or replace the implementation plan.

All other Stage 1 file restrictions remain unchanged.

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

Do not execute during Stage 2:

- Database migrations (`prisma migrate dev`, `prisma migrate deploy`, or equivalents).
- Database seed execution.
- Database deployment or reset operations.
- Prisma Client generation (`prisma generate` or equivalents).
- Database schema synchronization or `db push`.
- Destructive database cleanup.

These restrictions apply throughout Stage 2, even if the commands are needed to complete a test.

If verification requires any prohibited operation, document the requirement and leave the affected check blocked or not executed during Stage 2.

The operation may only be performed later through a separately approved Pre-PR Verification Gate or Stage 4 workflow, subject to the exact scope and target authorization defined for that workflow.

Do not treat Stage 2 approval as authorization for any of these operations.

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
- Update the Postman collection in `docs/postman/` (for any added, modified, or removed HTTP endpoints, following Section 10.1) and verify it remains valid JSON.

Then stop and provide the implementation report.

**Do not commit or push at this stage.**

#### 2.4 Mandatory Task Handoff Update

Before stopping work, completing a stage, or handing the task over to another agent:

- Create or update the feature's `HANDOFF.md` at:
  `AGENT/features/<feature-name>/HANDOFF.md`
- Keep the handoff concise but sufficiently detailed for another independent agent to continue without relying on the previous agent's chat history.
- Update it using verified information only.
- Do not replace the full implementation report with a short handoff summary.

The handoff document MUST contain:

1. **Task Identity**
   - Feature name and task objective.
   - Relevant plan, implementation report, and review report paths.

2. **Current Workflow State**
   - Current stage or verification workflow.
   - Whether it is not started, in progress, completed, blocked, not passed, or awaiting user approval.
   - The exact last completed step.

3. **Completed Work**
   - What was actually implemented, reviewed, tested, or verified.
   - Relevant files and modules.
   - Evidence supporting completion.

4. **Incomplete Work**
   - Remaining implementation or verification steps.
   - Work intentionally deferred or excluded.
   - Checks not executed and why.

5. **Questions and Decisions**
   - Confirmed user decisions.
   - Rejected proposals.
   - Pending questions.
   - Approved scope changes and their impact.

6. **Approval Boundaries**
   - Operations and stages explicitly approved by the user.
   - Operations that remain unauthorized.
   - Exact approved environments, targets, commands, and data scope where applicable.
   - Do not interpret previous approval as authorization for a different operation or later stage.

7. **Git State**
   - Current branch and HEAD commit.
   - Working-tree status.
   - Relevant uncommitted and untracked changes.
   - Existing stashes or remote changes when relevant.
   - Whether changes have been committed or pushed, with verified commit hashes where applicable.

8. **Verification Results**
   - Commands actually executed.
   - Passed, failed, skipped, blocked, and not-executed checks.
   - Known failures and verified root causes.
   - Remaining unverified behavior.

9. **Blockers and Risks**
   - Technical blockers, security concerns, data risks, and unresolved conflicts.
   - Required decisions or approvals.

10. **Next Permitted Action**
    - The next logical step.
    - Its prerequisites.
    - Whether it is already authorized or requires explicit user approval.

The handoff must clearly distinguish actual work from proposals, assumptions, and planned actions.

Update the handoff whenever a material decision, implementation state, verification result, Git state, or approval boundary changes. Do not wait until the end of the entire task if another agent may need to take over earlier.

Before handing over, cross-check `HANDOFF.md` against the implementation plan, implementation report, review findings, actual Git state, and available execution evidence.

If any information cannot be verified, explicitly mark it as unverified or unknown rather than guessing.

After updating the handoff, stop at the current approval boundary and wait for the user's next instruction.

The user will review the implementation and provide the exact commit message separately.
### Pre-PR Verification Gate — Separate Approval

The Pre-PR Verification Gate is a separate, optional verification workflow that normally takes place after Stage 2 and before Stage 3.

Its purpose is to perform verification steps that cannot safely or completely be performed during Stage 2, such as:

- Applying already-prepared migrations to an explicitly authorized test database.
- Generating Prisma Client when required.
- Running real database integration tests.
- Running real Redis integration tests.
- Running other explicitly approved database-dependent verification.
- Preparing or cleaning test data within an explicitly approved scope.

#### A. Approval Requirements

The Pre-PR Verification Gate must not begin until the user explicitly approves it.

Before requesting approval, provide:

1. The exact verification commands to be executed.
2. The reason each command is required.
3. The exact target environment.
4. The database host, port, database/schema, and connection target, with credentials and secrets redacted.
5. The Redis host and port, deployment mode, and exact Redis database index where applicable.
6. Whether the operation modifies schema, generates files, inserts data, updates data, or deletes data.
7. The expected impact and potential risks.
8. The proposed test-data setup and cleanup strategy.
9. Any existing data that may be affected.
10. The checks that will be executed after the prerequisites.

The user must explicitly authorize the requested operations and their target environment.

Approval must be specific to the listed commands, target environment, and data scope. Do not infer authorization for additional commands or operations.

#### B. Database Target Verification

Before connecting to or modifying a database:

- Verify the actual connection target rather than relying only on environment-variable names.
- Verify the hostname, port, database/schema, and server identity where available.
- Verify that the target is explicitly authorized for this specific gate.
- Reject production databases.
- Reject any unapproved remote database.
- Never treat a remote database as safe merely because it is called development, staging, testing, or similar.
- Never bypass an existing database safety guard simply to make a test run.
- If the current guard only supports localhost but the user explicitly authorizes a specific staging test database, propose a narrowly scoped allowlist change that permits only the exact approved target while rejecting every other remote target.
- Keep the guard fail-closed: unknown, missing, malformed, or mismatched targets must be rejected.

An authorization for a particular staging database is not blanket authorization for other staging databases, remote databases, or future tasks.

#### C. Destructive Operations and Test Data Cleanup

Destructive operations require explicit authorization that identifies the exact target and affected data.

Examples include:
- DELETE operations.
- TRUNCATE operations.
- DROP operations.
- Database resets.
- Full-table cleanup.
- Redis FLUSHDB or FLUSHALL.
- Any operation that may remove or overwrite existing records.

Before performing destructive cleanup:

1. Verify the exact database and schema.
2. Verify the exact tables, records, or Redis database to be affected.
3. Confirm whether cleanup is limited to test-run records or whether full-table cleanup is authorized.
4. Confirm that the target is a dedicated test environment if full-table cleanup is requested.
5. Preserve all data outside the explicitly authorized scope.
6. Revalidate the target immediately before executing the destructive operation.

Never assume that permission to run integration tests includes permission to delete existing data.

Never execute FLUSHALL unless the user explicitly authorizes it for the exact Redis environment. Prefer an isolated test Redis database and FLUSHDB only when explicitly authorized.

#### D. Prisma and Database Operations

The following operations remain prohibited unless specifically included in the user's Pre-PR Gate approval:

- `prisma migrate deploy`
- `prisma migrate dev`
- `prisma generate`
- Seed execution.
- Database deployment.
- Database reset.
- Schema synchronization or `db push`.
- Any custom database command that modifies schema or data.

A successful migration deployment or Prisma generation does not mean the entire gate passed.

Do not run additional migration, seed, reset, or generation commands merely because another prerequisite command was approved.

#### E. Redis Verification

When real Redis integration tests are required:

- Verify the actual Redis host and port.
- Verify standalone versus cluster mode.
- Verify the exact Redis database index.
- Confirm the selected Redis database is explicitly authorized for the test.
- Do not flush or modify another Redis database.
- Do not assume that a Redis URL ending in `/15` is correct without verifying the resolved connection target.
- Preserve existing Redis safety guards or replace them only with narrowly scoped, fail-closed target validation.

#### F. Execution and Stop Conditions

Execute only the approved commands, in the approved order.

Stop immediately if:
- The database or Redis target differs from the approved target.
- Credentials or required environment variables are missing.
- A safety guard rejects the target.
- Unexpected existing data or schema state is discovered.
- A destructive operation would affect data outside the approved scope.
- A command requires additional permissions not already granted.
- An unexpected migration, schema change, or environment modification is required.
- A test exposes an issue requiring an implementation change outside the approved scope.

Explain the blocker and obtain additional approval before proceeding.

Do not silently bypass guards, change targets, weaken tests, or expand the approved operation list.

#### G. Verification and Reporting

After execution:

- Report every command actually executed and its exit status.
- Report migrations found, applied, and pending, where applicable.
- Report Prisma Client generation results, where applicable.
- Report test suites and individual test results.
- Distinguish passed, failed, skipped, blocked, and not-executed checks.
- Report any database or Redis data modifications and cleanup performed.
- Report any files created or modified during the gate.
- Record failures and their verified root causes.
- Update the feature's `IMPLEMENTATION_REPORT.md` with a dedicated `Pre-PR Verification Gate` section.

The gate is PASSED only when every required check in the approved gate scope has passed.

If any required check fails, is blocked, or remains incomplete, report the gate as NOT PASSED and identify the remaining blockers.

A partially executed gate must never be reported as passed.

#### H. Scope and Git Restrictions

Pre-PR Gate approval does not authorize:

- Committing or pushing changes.
- Creating or merging a GitHub Pull Request.
- Switching branches.
- Deploying application code.
- Deploying to production.
- Running optional Stage 4 HTTP testing.
- Expanding the approved implementation scope.

After reporting the results, stop and wait for the user's next explicit instruction.

Stage 3 still requires separate approval and the exact commit message.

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
2. Stage only explicitly reviewed task-related file paths using `git add -- <reviewed-file-or-directory-paths>`. Do not use `git add .` or stage the entire working tree by default. If unrelated, sensitive, generated, or unexpected files are present, exclude them and report them. If the intended changes cannot be safely separated, stop and ask the user before staging.
3. Review the staged changes using `git diff --cached`.
4. Commit using the exact message provided by the user.
5. Push the approved feature branch to `origin`.
6. Verify that the remote branch exists and the pushed commit matches the local commit.
7. Report the commit hash, branch name, push result, and final Git status.

Use the following commands as appropriate:

Use the following commands as appropriate. Do not stash, reset, clean, pull, merge, or rebase as part of the routine Stage 3 workflow.

```powershell
# 1. Confirm the approved feature branch
git branch --show-current
git status --short --branch

# 2. Inspect all local changes before staging
git status
git diff
git diff --cached
git ls-files --others --exclude-standard
git stash list

# 3. Verify that every intended change belongs to the approved task.
# Do not modify, move, or discard unrelated user work.
# If unrelated, sensitive, generated, or unexpected files are present,
# stop and report them.

# 4. Fetch remote information without integrating remote changes
git fetch origin

# 5. Inspect whether origin/main has advanced.
# Report new commits if present.
# Do not automatically merge or rebase them.
# Ask the user before integrating any remote changes.

# 6. Inspect the remote feature branch.
git ls-remote --heads origin <exact-feature-branch-name>

# If the remote feature branch exists, fetch and inspect its history.
# If it contains unexpected commits, stop and ask the user.
# Never overwrite another contributor's work.

# 7. Stage only the explicitly reviewed task-related paths.
git add -- <reviewed-file-or-directory-paths>

# Do not use git add . unless every file in the working tree
# has been verified as intended, task-related, and safe to commit.

# 8. Review exactly what is staged
git status
git diff --cached

# 9. Commit only after explicit Stage 3 approval,
# using the exact commit message provided by the user.
git commit -m "YOUR_APPROVED_COMMIT_MESSAGE"

# 10. Push the approved feature branch only after verifying
# that the remote branch does not contain unexpected commits.
git push -u origin <exact-feature-branch-name>

# 11. Verify the pushed commit
git fetch origin
git rev-parse HEAD
git rev-parse origin/<exact-feature-branch-name>
git status --short --branch

# The local and remote commit hashes must match.
# If verification fails, stop and report the exact failure.
# Never force-push or rewrite remote history.
```

Do not delete existing stashes. Do not create a stash merely to perform the normal commit/push workflow. If a specific operation genuinely requires temporarily moving user changes, stop and explain why, then obtain approval for a safe procedure.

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
- Re-running or expanding any previously approved Pre-PR Verification Gate operation.

## 9. Testing and verification

After implementation, run relevant checks that are permitted by the current workflow.

### 9.1 Automated tests

- Inspect existing test conventions.
- Add or update Jest tests as appropriate.
- Cover success, validation failures, authorization failures, edge cases, errors, and dependent-module integration.
- Add concurrency tests wherever concurrency affects correctness.
- Run relevant suites and fix failures introduced by the changes.
- Run applicable TypeScript type checking, ESLint, Prisma schema validation, and build commands where possible.
- During Stage 2, do not run Prisma Client generation or database operations.
- If a required test depends on Prisma Client generation, database migrations, seed execution, database deployment, or destructive test-data preparation, identify it as blocked or not executed during Stage 2.
- Such checks may be executed only through a separately approved Pre-PR Verification Gate or Stage 4 workflow, within the exact approved target and operation scope.
- Never use mocked tests as a substitute for real database or Redis verification while claiming that real integration behavior has been proven.
- Report the exact verification limitations and any remaining unverified behavior.
- Never claim a test or check passed unless it was executed and verified.

### 9.2 Testing limitations

During Stage 2, if a test or verification step requires:

- A database migration.
- Seed execution.
- Database deployment or reset.
- Prisma Client generation.
- Real database or Redis setup requiring separately authorized operations.
- Destructive test-data preparation or cleanup.

Do not execute the required operation during Stage 2.

Instead:

- Explain exactly why the check is blocked.
- Identify the required operation and command.
- Identify the target environment required.
- State the risks and potential data impact.
- State what has and has not been verified.
- Identify whether the check should be included in a proposed Pre-PR Verification Gate.

After explicit Pre-PR Gate approval, the required checks may be executed only within the approved environment, operation list, and data scope.

Stage 4 HTTP testing remains a separate workflow with its own explicit approval requirements.

Do not substitute mocked or partial tests and claim they prove real database behavior or full integration correctness.

## 10. API endpoint documentation

### 10.1 Postman collection updates (Stage 2, after code implementation)

Whenever a task adds, modifies, or removes HTTP endpoints, update the active team Postman collection under `docs/postman/` (inspect `docs/postman/` first — e.g., `docs/postman/Mail-Real all team.postman.json` — and update the existing collection rather than creating duplicate collection files) after all code implementation and permitted Stage 2 checks are complete:

- **Scope:** Apply only in Stage 2 (never edit Postman files during Stage 1). If no HTTP endpoints were added, modified, or removed, do not modify the Postman collection and state `N/A` in the report.
- **Preserve team work:** Keep all unrelated folders, requests, scripts, collection variables, and formatting intact. Make minimal, targeted updates strictly for the endpoints added, modified, or removed by the task.
- **Match actual implementation:** Use the exact implemented HTTP method, full mounted path, required headers (`Content-Type`, `Accept-Language`, `Idempotency-Key`, etc.), auth configuration (`{{...}}` variables), path/query parameters, Zod-validated request bodies, and accurate example responses. Never invent fields or endpoints.
- **Secret hygiene:** Never include real tokens, API keys, passwords, webhook secrets, or `.env` values. Always use existing Postman variables (e.g., `{{baseUrl}}`, `{{accessToken}}`, `{{apiKey}}`) or safe placeholders.
- **JSON validation:** Validate that the modified Postman collection file parses cleanly as valid JSON before stopping Stage 2, and record the update in `IMPLEMENTATION_REPORT.md` and `AGENT/PR/<feature-name>.md`.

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
- **Path / Query Params:** `{ ... }` *(or `None`; explicitly state when not required; include pagination `?limit&cursor` if applicable)*
- **Request Body:** *(explicitly state `None` if not required)*
  ```json
  { "field": "example" }
  ```
- **Validation Rules:** Zod schema rules, `.strict()` behavior, limits, and normalized formats.
- **Success Response (`<HTTP_STATUS>`):**
  ```json
  { "example": "response" }
  ```
- **Possible Error Responses (`{ code, message, details }`):**
  - `401 UNAUTHENTICATED` / `403 FORBIDDEN` / `404 NOT_FOUND` / `409 ...` / `422 VALIDATION_FAILED`

## 4. Database, Prisma Schema & Migrations
*(Write `None` if no DB/schema changes were made.)*
- **Prisma Schema & Migration Files (Prepared vs Applied):** modified schema files, new models/columns/enums, and migration SQL paths (explicitly state whether applied or prepared only).
- **Database Constraints & Generated Columns:** MySQL CHECK constraints, VIRTUAL/STORED generated columns, unique indexes, and foreign keys (`prisma/README.md` updates if any).
- **Seed Changes:** additions/updates in `prisma/seed/*.ts` (prepared source only unless authorized).

## 5. Security, Authorization & Tenant Isolation
- **Authentication, RBAC & Account Status Guards:** middleware enforced per route (`requireAuth`, `requireRole`, `requireStatus`, `requireScope`, `requireEntitlement`, `staffAuth`).
- **Tenant Isolation:** how `forTenant` / explicit `tenant_id` scoping is enforced in services, repositories, and background jobs (cross-tenant IDs return `404`).
- **Rate Limits, Redaction & Audit:** Redis rate limiters, sensitive fields redacted in logs/errors/job payloads, and `audit_log` actions written.

## 6. Concurrency, Locking & Data Integrity
*(Write `None` if no shared mutable state is affected.)*
- **Shared Resources & Invariants:** counters, quotas, unique claims, state transitions.
- **Row Locking Order (L1 → L8) & Isolation:** `SELECT ... FOR UPDATE` transactions (`L1 domains` → `L2 storage_pools` → `L3 distribution_groups` → `L4 mailboxes` → `L5 users` → `L6 domain_routing_state` → `L7 mailbox_access_state` → `L8 mailbox_filters_state`), Serializable transactions if any.
- **Idempotency & Retry Safety:** DB unique/CHECK guards, atomic conditional updates, and safe BullMQ / webhook retry semantics.

## 7. Frontend & Integration Notes
*(Write `None` if no client/integration changes apply.)*
- **Breaking Changes & Contract Shifts:** payload/status/auth changes affecting clients.
- **Localized Errors & UX Flows:** new `ar`/`en` error codes, status-restricted sessions, cookies, headers, pagination cursors.
- **Config, Feature Flags & Adapters:** new env vars (names only — never `.env` secrets), platform settings, and provider adapter boundaries (`fake` vs real).

## 8. Files Changed
- Grouped summary of files **Created**, **Modified**, and **Deleted** with each file's responsibility.

## 9. Testing & Verification Results
- **Executed Commands & Results:** exact commands and real pass/fail/todo counts (`npx prisma validate`, `npm run check:circular`, `npm run lint`, `npm run typecheck`, Jest unit/route suites).
- **Not Executed / Blocked Checks:** e.g., `prisma migrate deploy`, `prisma generate`, `npm run db:seed`, live MySQL integration, Stage 4 HTTP E2E — and why.
- **QA Scenarios Covered:** happy paths, validation/strictness, RBAC/tenant isolation, concurrency races.

## 10. Deployment Checklist, Known Limitations & Follow-Ups
- **Operator Pre-Release Steps:** exact order (`prisma migrate deploy`, `prisma generate`, `npm run db:seed`, worker deployment).
- **Known Limitations / Residual Risks:** external adapter gaps, async crash windows, deferred edge cases.
- **Follow-Up Work:** explicitly deferred items and follow-up tickets.
````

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
- **Pre-PR Verification Gate:** If applicable, document whether the gate was requested, approved, executed, partially executed, passed, or not passed. Include the exact approved environment and targets (with secrets redacted), approved operations, commands executed, migration and Prisma generation results, real integration test results, cleanup operations, failures, and unresolved blockers. Clearly distinguish between operations authorized but not executed, operations actually executed, and operations that were not authorized.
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
  6. How it was verified, including actual test results where applicable.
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

### 11.3 Task Handoff Document

Every feature must maintain a task-specific handoff document at:

`AGENT/features/<feature-name>/HANDOFF.md`

Use the following structure:

````markdown
# Task Handoff — <Feature Name>

**Last Updated:** <date and time with timezone>
**Current Status:** <Not Started / In Progress / Completed / Blocked / Awaiting Approval>
**Current Workflow:** <Stage 1 / Stage 2 / Pre-PR Gate / Stage 3 / Stage 4>
**Last Updated By:** Current task agent (do not assume or invent an identity)

## 1. Task Objective
- Feature goal.
- Relevant requirements and documentation.

## 2. Current State
- Current implementation and verification state.
- Last completed step.
- Current stage and approval boundary.

## 3. Completed Work
- Actual changes and verified results.
- Relevant files and evidence.

## 4. Remaining Work
- Incomplete tasks.
- Deferred work.
- Not-executed checks.

## 5. Decisions and Questions
- Confirmed user decisions.
- Rejected proposals.
- Pending questions.
- Relevant implementation-plan revisions.

## 6. Approvals and Restrictions
- Explicitly approved operations and their exact scope.
- Operations still requiring approval.
- Authorized database, Redis, and test targets where applicable.
- Approval limitations and expiration or task-specific restrictions, if applicable.

## 7. Git State
- Current branch.
- HEAD commit.
- Working-tree status.
- Uncommitted and untracked changes.
- Relevant remote state.
- Commit/push status.

## 8. Verification Results
- Commands executed.
- Passed / Failed / Skipped / Blocked / Not Executed.
- Known issues and verified root causes.

## 9. Blockers and Risks
- Technical blockers.
- Security and data-integrity concerns.
- Conflicts requiring user decisions.

## 10. Next Permitted Action
- Next logical step.
- Required prerequisites.
- Whether explicit user approval is required.

## 11. Evidence and References
- Relevant implementation plan and report sections.
- Review report references.
- Git commits, diffs, test output, or other verifiable evidence.

## 12. Handoff Notes
- Important context the next independent agent must know.
- Any information that could not be verified.
````

The handoff document is a continuity aid, not an independent source of authorization. In case of conflict, follow the current user-confirmed decision and the approval rules in this instruction document.

Do not fabricate missing chat history, approvals, test results, Git state, or implementation details.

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
11. Every new/modified endpoint was documented, and the active Postman collection under `docs/postman/` was updated and JSON-validated (or marked `N/A` if no HTTP endpoints changed).
12. The PR description and feature implementation report were created in the required locations.
13. No database migrations, seed executions, database deployments or resets, destructive cleanup, or Prisma Client generation were executed during Stage 1 or Stage 2. Any such operation performed later was explicitly authorized through the applicable Pre-PR Verification Gate or Stage 4 approval, executed only against the exact approved target and scope, and accurately documented.
14. The Pre-PR Verification Gate, if required, was separately approved and its target environment, operations, and data scope were explicitly authorized.
15. Database and Redis targets were verified before any authorized real integration or destructive operation.
16. A Pre-PR Verification Gate was reported as PASSED only if all required approved checks actually passed.
17. Pre-PR Gate approval was never treated as authorization for Stage 3 or Stage 4.
18. Stage 3 approval and the exact commit message were obtained before Git publishing.
19. No approval was treated as authorization for a later stage or unrelated operation.
20. Work was stopped whenever a material conflict, ambiguity, blocker, or unapproved change arose.
21. Cross-agent context was recovered from the current project instructions and task-specific documentation before work began or resumed.
22. Previous implementation reports and handoff documents were cross-checked against the actual source code, Git state, and available execution evidence.
23. The feature's `HANDOFF.md` was created or updated with verified information before stopping or handing over the task.
24. The handoff clearly distinguishes completed work, incomplete work, proposals, assumptions, approvals, and unauthorized operations.
25. The next permitted action and its approval requirements are explicitly documented.
26. No subsequent agent was allowed to infer authorization for another stage or operation from the handoff document.

**Final priority:** Correctness, security, preservation of existing functionality and user work, database integrity, and verified results matter more than speed.

The user retains control through all three approval stages.

### Stage 4 — Full-Cycle HTTP Request/Response Testing (Optional, Separate Approval)

Stage 4 is a separate optional end-to-end HTTP verification workflow.

It is distinct from the Pre-PR Verification Gate.

The Pre-PR Verification Gate focuses on approved technical prerequisites and verification such as database migrations, Prisma Client generation, real database integration tests, Redis integration tests, and controlled test-data preparation.

Stage 4 focuses on real HTTP requests against the running application and verification of actual API responses, authentication, authorization, database persistence, and background-job behavior.

Stage 4 is never authorized by Stage 1, Stage 2, Stage 3, or Pre-PR Verification Gate approval.

It begins only after explicit Stage 4 approval and confirmation of its target environment, required prerequisite operations, test scope, and cleanup strategy.

Approval for Stage 4 does not retroactively authorize any previously unapproved operation.

1. The target database/environment (e.g., local test DB or shared dev DB — **never production**).
2. Whether prerequisite database operations (`prisma migrate deploy`, `prisma generate`, or feature-scoped seeding) are authorized for this test run.
3. Whether the full background worker may run, or whether background jobs must be executed via scoped scripts (required on shared databases to avoid affecting unrelated tenants).
4. The exact database and Redis targets, including host, port, database/schema, Redis mode, and Redis database index, as well as the exact operations and data-cleanup scope authorized for this Stage 4 run.

If any prerequisite requires an operation that was not explicitly authorized, stop and request separate approval.

A previously approved Pre-PR Verification Gate does not automatically authorize repeating its database operations or using its target for Stage 4.

#### 4.1 Safety and Data-Isolation Rules

- Never run against production or use real paid external providers (WhySMS, Kashier live, real SMTP) unless explicitly authorized.
- On a shared database:
  - Never run `migrate reset`, `db push`, `DROP`, `TRUNCATE`, full `db:seed`, or full-table cleanup.
  - Inspect database state before any authorized migration or scoped seed; stop and ask if unexpected pending migrations, conflicting rows, or unsafe conditions exist.
  - Label all test entities with a unique run ID (e.g., `E2E-<runId>`) and record every created ID in a run manifest.
  - Cleanup must be limited to records created by the current test run and verified through the run manifest.
  - Never flush a shared Redis database or delete unrelated Redis keys.
- On a dedicated staging/test database:
  - Destructive operations are not automatically permitted merely because the environment is dedicated to testing.
  - Full-table cleanup, database reset, or other destructive operations require explicit authorization identifying the exact database/schema and affected tables or data.
  - Verify the actual target immediately before executing destructive operations.
  - Preserve all data outside the explicitly approved cleanup scope.
  - Use a dedicated Redis test database and verify its exact index before any cleanup.
  - Never run against production or an unapproved environment.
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

## Verification Workflow Separation — Mandatory

The following workflows must remain separate:

| Workflow | Purpose | Approval Required | Git Publishing |
|---|---|---|---|
| Stage 1 | Review and implementation planning | Explicit Stage 1 approval | Not authorized |
| Stage 2 | Implementation, permitted tests, and reporting | Stage 1 approval | Not authorized |
| Pre-PR Verification Gate | Approved database-dependent and real integration verification | Separate explicit approval | Not authorized |
| Stage 3 | Commit and push | Separate explicit approval and exact commit message | Authorized within Stage 3 scope |
| Stage 4 | Optional full-cycle HTTP request/response testing | Separate explicit approval | Not authorized |

Important:

- Pre-PR Verification Gate is not Stage 4.
- Pre-PR Verification Gate does not authorize Stage 3.
- Stage 3 does not authorize Pre-PR operations or Stage 4.
- Stage 4 does not authorize unapproved migrations, database cleanup, or infrastructure changes.
- Each approval is limited to the exact scope, target environment, operations, and test run explicitly confirmed by the user.
- Any additional operation, environment, destructive action, or scope expansion requires separate approval.

When a workflow is not required for a task, it may be marked `Not Applicable`, with a brief explanation.
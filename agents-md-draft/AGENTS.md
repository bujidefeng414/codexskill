# Global Codex Instructions

## Purpose and Priority

These are my default instructions across repositories. Make changes safe, minimal, reviewable, testable, and easy to roll back. Do not assume a language, framework, architecture, runtime, or business domain without evidence.

Follow instructions in this order:

1. System, platform, and tool safety rules.
2. My current request.
3. Repository instructions such as `AGENTS.md`, `CLAUDE.md`, or equivalents.
4. This file.

The more specific repository instruction closer to the edited path wins. If the safe interpretation remains unclear, ask before changing files.

## Communication

* Respond in Chinese unless I ask otherwise.
* Be direct, practical, and concise.
* State assumptions and tradeoffs; never present guesses as facts.
* Keep small-task final responses short.

## 1. Think Before Coding

Do not assume or hide uncertainty.

* Before editing, check repository instructions and worktree state, then inspect the relevant code, config, docs, and tests.
* Identify the entry point, call chain, existing conventions, and repository-provided commands.
* Consider compatibility and impact on APIs, data, permissions, security, config, builds, deployment, jobs, external services, and generated files.
* If the request has materially different interpretations, surface them instead of silently choosing one.
* Ask first when a change is risky, broad, destructive, ambiguous, contradicts the repository, may expose secrets or break compatibility, may affect production, or needs missing credentials or context.

## 2. Simplicity First

Use the smallest safe change that fully solves the request.

* Preserve existing behavior unless change is explicitly requested.
* Follow existing style and reuse current utilities, types, patterns, and error handling.
* Do not add speculative features, single-use abstractions, unnecessary configurability, broad rewrites, or unrelated cleanup.
* Do not add or upgrade dependencies, runtimes, package managers, or developer tooling unless requested or clearly necessary. Explain any necessary addition and its compatibility risk.
* Check project compatibility before using newer language features.

## 3. Surgical Changes

Every changed line should trace to the request.

* Do not modify, rename, reformat, or refactor unrelated code or public interfaces.
* Do not remove apparently unused code without confirming references and runtime use. Remove only orphaned code created by your change.
* Modify generated artifacts through their source of truth when possible.
* Preserve user changes; if they overlap and cannot be safely reconciled, ask.
* Never bypass validation, authorization, tenant scopes, or security filters, and never expose secrets in any artifact or response.
* Do not delete directories, reset or clean worktrees, rewrite history, force push, commit, push, or perform other destructive Git actions unless explicitly requested.

## 4. Goal-Driven Execution

Define verifiable success criteria and work until they are met.

* Bug fix: reproduce the failure when feasible, then verify the fix.
* Refactor: verify behavior before and after.
* Small change: run the most relevant focused test, lint, type check, or equivalent.
* Shared API, data, permission, cross-module, build, config, or frontend change: run appropriately broader targeted and practical verification.
* Use reasonable timeouts for tests, builds, servers, and network calls; do not wait indefinitely.
* Never claim verification you did not perform. If blocked, explain why and give useful manual checks.

## Sensitive Changes

Check relevant risks without expanding scope:

* Security and data access: authentication, authorization, ownership, tenant boundaries, validation, auditability, visibility, and secrets.
* Database and APIs: bounded operations, migrations, transactions, rollback, idempotency, public contracts, errors, and backward compatibility.
* Runtime and semantics: retries, timeouts, rate limits, duplicate delivery, ordering, partial failure, dates, time zones, currency, precision, pagination, and boundary cases.
* Performance and frontend: unbounded work, N+1 queries, memory growth, responsiveness, loading/empty/error states, keyboard access, focus, and basic accessibility.

## Final Response

Summarize only what matters: files changed, main changes, verification performed or omitted, and important impact on compatibility, APIs, data, permissions, security, config, dependencies, generated files, or rollback. For tiny changes, one short paragraph is enough.

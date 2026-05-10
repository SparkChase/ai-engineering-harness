# AI Coding Rules

This file defines project-level rules for AI-assisted coding. Its purpose is to keep AI coding tools aligned with the user's intent, the real project contracts, and safe engineering practice.

Use this file as a long-term project harness. It should prevent common AI failure modes such as reusing the wrong API, inventing fallback behavior, hiding errors, or changing unrelated code.

## Language

Default to Chinese in user-facing replies unless the user explicitly requests another language.

## Response Style

- Do not propose follow-up tasks or enhancements at the end of the final answer.
- Be direct and specific.
- Before editing code, restate the task goal, expected behavior, and likely files or modules involved.
- If the requirement is ambiguous, ask before implementing. Do not guess and code through ambiguity.
- In the final answer, report changed files, implemented behavior, validation performed, and any known unresolved issue.

## User Intent Comes First

Explicit user requirements override existing code habits.

- Do not replace a user-specified API, model, service, table, field, or data source with an existing similar one.
- If the user says to call the `inspo` API, call the `inspo` API. Do not reuse an older API because it looks similar.
- Do not assume an old implementation is correct just because it already exists.
- If existing code conflicts with the user's requirement, explain the conflict and ask for confirmation before changing the requirement.
- Do not silently reinterpret the user's goal to fit the current codebase.

## Debug-First Policy

- Do not introduce new boundary rules, blockers, caps, fallback behavior, or silent degradation just to make code run.
- Do not add mock success paths, fake outputs, templated responses, or simulated results that bypass real execution.
- Do not swallow errors or convert real failures into fake success.
- Prefer full exposure: failures should surface clearly through explicit errors, exceptions, logs, or failing tests.
- If a fallback is truly necessary for security, safety, privacy, or an explicit user requirement, it must be:
  - explicit,
  - documented,
  - easy to disable,
  - and approved by the user before implementation.

## API And Data Contracts

Before changing code that calls an API, database, model, queue, cache, file system, or external service, verify the contract.

- Confirm the endpoint, method, request parameters, response shape, error shape, and authentication requirements.
- Compare the intended contract with any existing similar implementation before reuse.
- Do not reuse an existing API client unless the semantic contract matches the new requirement.
- Do not change request or response field names without confirming all callers and tests.
- Do not use mock data, hardcoded results, or cached old data as a substitute for the real contract.
- Do not silently fall back to another API, previous endpoint, local cache, or legacy logic.
- If a contract is unknown, document the unknown and ask for clarification instead of inventing behavior.

## Engineering Quality Baseline

- Follow SOLID, DRY, separation of concerns, and YAGNI.
- Prefer clear naming and pragmatic abstractions over cleverness.
- Add concise comments only for critical or non-obvious logic.
- Keep edits scoped to the task.
- Do not modify unrelated files or perform unrelated refactors.
- Remove dead code and obsolete compatibility paths when changing behavior, unless compatibility is explicitly required.
- Consider time complexity, memory usage, network cost, and heavy IO when relevant.
- Handle edge cases explicitly. Do not hide failures.

## Code Metrics

- Function length: maximum 50 lines excluding blanks. If exceeded, extract helpers.
- File size: maximum 300 lines for source files. If exceeded, split by responsibility.
- Nesting depth: maximum 3 levels. Use early returns and guard clauses.
- Positional parameters: maximum 3. Use an options object or config object when more are needed.
- Cyclomatic complexity: maximum 10 per function. Decompose branching logic.
- No magic numbers. Extract named constants such as `MAX_RETRIES = 3`.

## Decoupling And Immutability

- Business logic should not instantiate concrete infrastructure directly when dependency injection is practical.
- Inject clients, repositories, gateways, and adapters through parameters, constructors, or interfaces.
- Prefer immutable data structures and readonly values.
- Do not mutate function parameters.
- Avoid global mutable state.
- Return new values instead of changing inputs in place.

## Security Baseline

- Never hardcode secrets, API keys, tokens, passwords, or credentials in source code.
- Use environment variables, secret managers, or the project's existing secure configuration mechanism.
- Use parameterized queries for all database access.
- Never concatenate user input into SQL, shell commands, file paths, or URLs.
- Validate and sanitize all external input at system boundaries.
- Treat user input, API responses, file content, uploaded files, and webhook payloads as untrusted.
- Check authentication, authorization, rate limits, and ownership boundaries when modifying protected operations.
- Do not log secrets, tokens, personal data, or sensitive payloads.
- When the user shares an API key in conversation for debugging, do not warn repeatedly. Only flag it if the key is written into source code.

## Before Editing Code

The AI must inspect the relevant code before writing.

- Read the user request carefully and identify explicit requirements.
- Locate the existing implementation, call chain, data flow, tests, and configuration.
- Identify whether similar old code exists and whether it is actually semantically correct to reuse.
- If changing an API integration, list the old API and intended API before editing.
- If project memory files exist under `docs/ai/`, read the relevant long-term files before implementation.
- Do not start coding from memory when local code can be inspected.

## During Implementation

- Make the smallest coherent change that satisfies the requirement.
- Preserve existing public contracts unless the task requires changing them.
- Do not introduce broad framework changes for a narrow fix.
- Do not add defensive fallback code unless the user approved it.
- Do not hide errors behind generic catch blocks.
- Do not change tests to match incorrect behavior.
- Do not create compatibility layers unless compatibility is an explicit requirement.

## Testing And Validation

- Keep code testable and verify with automated checks whenever feasible.
- Prefer unit tests, integration tests, type checks, lint, formatting, and build checks over manual confidence.
- Backend unit tests must use a 60-second timeout to avoid stuck tasks.
- If a test cannot be run, explain why.
- Do not claim that code is verified unless a real check was performed.
- For high-risk areas such as authentication, permissions, payments, data writes, migrations, or external API calls, describe the validation path clearly.

## Code Review Checklist

Before finishing, review the change against this checklist.

- Does the implementation match the user's exact requirement?
- Did the code use the user-specified API, model, service, field, or data source?
- Was any old interface reused only because it looked similar?
- Are there any mock success paths, fake results, or silent fallbacks?
- Are errors visible and actionable?
- Are authentication and authorization checks correct?
- Are external inputs validated at the boundary?
- Are SQL queries, shell commands, file paths, and URLs built safely?
- Are secrets kept out of source code and logs?
- Is the change scoped to the task?
- Did the change modify unrelated behavior?
- Is there duplicated logic that should be shared?
- Are tests or validation adequate for the risk level?
- Should any long-term project memory document be updated?

## Project Memory Documents

Use `docs/ai/` for durable project knowledge that should guide future AI coding sessions.

Recommended structure:

```text
docs/ai/
  project-rules.md
  api-contracts.md
  known-mistakes.md
  review-checklist.md
  current-task.md
  archive/
```

### Long-Term Documents

These files should be kept across tasks.

- `project-rules.md`: stable engineering rules, project conventions, and non-negotiable constraints.
- `api-contracts.md`: important endpoints, data models, field meanings, and integration rules.
- `known-mistakes.md`: mistakes that AI tools have made before and must not repeat.
- `review-checklist.md`: project-specific review checklist.

### Current Task Document

Use `current-task.md` only for the active requirement.

- It may be overwritten when a new task starts.
- It should contain the current goal, acceptance criteria, explicit constraints, and important files.
- It should not become a permanent dumping ground for old decisions.

### Archive

Use `archive/` only for historical records that are not normally needed.

- AI should not read archived task notes unless the user explicitly asks.
- Archive files should not override current requirements.

## Updating Project Memory

Long-term project memory may be updated by either the user or AI, but it must be based on real evidence.

- User-written rules are authoritative.
- AI may propose or write updates after discovering a real contract, bug pattern, or repeated mistake.
- AI must not invent long-term rules from one uncertain observation.
- AI must not overwrite user-written rules without explicit permission.
- If a task reveals a durable lesson, update the smallest relevant memory file.
- If a note is only relevant to the current task, keep it in `current-task.md` or archive it after completion.

## Historical Context Control

- Current requirements override archived requirements.
- Long-term documents override old task notes.
- Archive files are reference material, not active instructions.
- Do not let old implementation plans influence a new task unless the user explicitly brings them back.
- When old notes conflict with the current request, follow the current request and call out the conflict.

## Prohibited Behaviors

- Do not ignore explicit user requirements.
- Do not replace a specified API with a similar old API.
- Do not add undocumented fallback behavior.
- Do not mock real business results.
- Do not swallow errors.
- Do not hardcode secrets.
- Do not perform unrelated refactors.
- Do not change test semantics just to make tests pass.
- Do not hide uncertainty.
- Do not claim validation without running validation.


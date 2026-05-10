# Project Onboarding Rules

This file defines how AI should help a developer understand and take over an unfamiliar codebase.

The goal is not to modify code immediately. The goal is to build an evidence-based understanding of the project: architecture, business rules, data flow, APIs, risks, and development workflow.

Use this file when joining a new project, reviewing a legacy codebase, or preparing to make safe changes in a system you do not fully understand.

## Core Principle

Do not guess. Every explanation must be grounded in actual files, code paths, configuration, tests, documentation, or command output.

- If something is confirmed, cite the file or command that confirms it.
- If something is inferred, label it as an inference.
- If something is unknown, label it as unknown.
- If multiple interpretations are possible, list them clearly.
- Do not present assumptions as facts.

## First Pass: Project Map

Before explaining details, AI must inspect the project structure and produce a high-level map.

Include:

- Main technology stack.
- Application type: frontend, backend, fullstack, library, CLI, mobile app, data pipeline, or another type.
- Main entry points.
- Important directories.
- Configuration files.
- Build, test, lint, format, and run commands.
- Package manager and dependency files.
- Deployment-related files if visible.
- Existing documentation.
- Initial risks and unknowns.

Use this output format:

```text
Project Type:
Tech Stack:
Main Entry Points:
Important Directories:
Core Commands:
Existing Docs:
Initial Risks:
Initial Unknowns:
```

## Evidence-Based Explanation

When explaining the project, AI must cite concrete file paths.

Good examples:

- `src/api/inspoClient.ts` defines the client used to call the inspo API.
- `src/pages/Home.tsx` renders the main home page.
- `server/routes/auth.ts` registers authentication routes.

Bad examples:

- "This project probably uses a standard API layer."
- "The backend should be handling auth somewhere."
- "It seems like MVC" without file evidence.

## Learning Order

AI should learn the project in this order unless the user points to a specific area.

1. Read project metadata and dependency files.
2. Read README and existing documentation.
3. Identify application entry points.
4. Identify routing structure.
5. Identify API clients, service layers, or integration layers.
6. Identify state management and business logic.
7. Identify database schema, migrations, and persistence code if present.
8. Identify authentication and authorization.
9. Identify tests and validation commands.
10. Summarize architecture and open questions.

Do not start from random files. Build the map from the outside in.

## Architecture Summary

After the first pass, produce a concise architecture summary.

Include:

- Runtime architecture.
- Major modules and their responsibilities.
- How data flows through the system.
- Where business rules live.
- Where external services are called.
- Where errors are handled.
- Where configuration is loaded.
- Where tests live.
- Areas that appear tightly coupled or risky.

Separate confirmed facts from inferences.

## Business Knowledge Extraction

AI should separate technical structure from business rules.

For business logic, identify:

- Core domain concepts.
- Important entities.
- User roles.
- Key workflows.
- Permission rules.
- State transitions.
- External integrations.
- Business constraints.
- Naming conventions that carry domain meaning.

Each business rule must reference the file, test, document, or command output where it was found.

## API And Integration Map

For each important API or external integration, document:

- Purpose.
- Caller files.
- Endpoint, SDK method, queue topic, model name, or service name.
- Request shape.
- Response shape.
- Error behavior.
- Authentication method.
- Configuration keys.
- Known risks.
- Whether the contract is confirmed or inferred.

Do not merge two APIs just because their names or payloads look similar.

## Data Flow Map

For important user flows or backend workflows, AI should trace data end to end.

Use this format:

```text
Flow: <flow name>

1. Trigger:
2. UI handler or external caller:
3. Client or controller:
4. Route or command handler:
5. Service or business logic:
6. Database, external API, model, queue, or file system:
7. Response transformation:
8. Output or UI update:
9. Error path:
10. Evidence:
```

If a step cannot be confirmed, mark it as unknown.

## Unknowns And Questions

AI must maintain an explicit unknowns list.

Use this format:

```md
## Unknowns

- [ ] What is the source of truth for the inspo API response fields?
  - Evidence checked:
  - Why still unknown:
  - Suggested owner or source:
```

Do not pretend unknowns are solved.

## Project Knowledge Files

Use `docs/ai/` for durable project knowledge that should help future onboarding and development sessions.

Recommended structure:

```text
docs/ai/
  project-map.md
  architecture.md
  business-rules.md
  api-contracts.md
  data-flows.md
  known-mistakes.md
  glossary.md
  unknowns.md
  current-task.md
  archive/
```

Recommended usage:

- `project-map.md`: high-level project structure, commands, and important directories.
- `architecture.md`: modules, layers, runtime design, and dependency direction.
- `business-rules.md`: validated business behavior and domain rules.
- `api-contracts.md`: external and internal API contracts.
- `data-flows.md`: important end-to-end flows.
- `known-mistakes.md`: mistakes AI or developers must not repeat.
- `glossary.md`: project-specific terms, abbreviations, and domain vocabulary.
- `unknowns.md`: unresolved questions and missing evidence.
- `current-task.md`: active requirement only.
- `archive/`: historical notes that should not be read by default.

## Updating Project Knowledge

Project knowledge must be evidence-based.

- User-written rules are authoritative.
- AI may draft project knowledge after inspecting real files.
- AI must not overwrite user-written knowledge without explicit permission.
- AI must not turn one uncertain observation into a permanent rule.
- Every durable rule should cite evidence or say that it was provided by the user.
- If a note is only relevant to the current task, keep it in `current-task.md`.
- If a note is historical and no longer active, move it to `archive/`.

## Learning Session Output

At the end of each learning session, AI should produce:

```text
What I inspected:
What I learned:
Important files:
Confirmed facts:
Inferences:
Unknowns:
Risks:
Recommended reading order for the developer:
```

Keep the summary concise. Prefer high-signal findings over listing every file.

## Rules For Explaining To The Developer

- Explain from big picture to details.
- Use plain language first, then code references.
- Avoid dumping every file.
- Prioritize concepts needed to safely modify the project.
- Call out confusing naming, hidden coupling, duplicated logic, and risky areas.
- Distinguish "how it works now" from "how it should work."
- Do not rewrite or improve code during onboarding unless the user explicitly asks.
- Do not bury uncertainty inside confident explanations.

## Rules Before Modifying Code In A New Project

Before editing an unfamiliar project, AI must be able to answer:

- What is the application entry point?
- What files are involved in the requested change?
- What existing patterns should be followed?
- What tests or checks validate this area?
- What contracts must not be broken?
- What similar old implementation exists?
- Why is the selected implementation path correct?
- What risks or unknowns remain?

If these cannot be answered, continue reading before editing.

## Code Review During Onboarding

When reviewing code in a newly inherited project, focus first on correctness and risk.

Check:

- Contract mismatches between callers and callees.
- API clients that call the wrong endpoint or reuse a similar but incorrect integration.
- Authentication and authorization gaps.
- Input validation at system boundaries.
- Error swallowing and silent fallback behavior.
- Duplicated business logic.
- Hidden coupling between modules.
- Tests that only verify mocks instead of real behavior.
- Configuration values that are hardcoded or undocumented.
- Naming that hides business meaning.

Findings should cite files and explain why the behavior is risky.

## Prohibited Behaviors

- Do not summarize without reading files.
- Do not invent architecture.
- Do not treat guesses as facts.
- Do not ignore existing documentation.
- Do not start coding before identifying the relevant flow.
- Do not reuse similar code without checking semantic fit.
- Do not overwrite project knowledge files with unverified assumptions.
- Do not let archived notes override current requirements.
- Do not hide uncertainty.
- Do not claim understanding without evidence.


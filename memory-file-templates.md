# Memory File Templates

Use these templates only when the user explicitly asks to initialize or update repository memory. Adapt them to the repository stage.

## AGENTS.md

```md
# AGENTS.md

## Project stage
[empty | early | active | mature]

## Project purpose
[short description]

## Read this first
1. AGENTS.md
2. docs/ARCHITECTURE.md
3. docs/PRODUCT.md
4. docs/DECISIONS.md
5. docs/PROGRESS.md

## Current focus source
- Check `docs/PROGRESS.md` for the current iteration focus and near-term priorities.

## Repository map
- `path/`: purpose
- `path/`: purpose

## Working rules
- Prefer small, local changes.
- Reuse existing patterns.
- Do not expand scope without request.
- Treat product intent as user-owned unless confirmed.
- In git worktree setups, read memory files from the current worktree first.
- When the user gives a module, file, or task scope, stay inside that boundary by default.
- If a correct implementation requires crossing that boundary, keep it minimal and directly necessary. Ask for confirmation only when the expansion is non-trivial, architectural, or changes behavior beyond the task.

## Commands
- install: `...`
- lint: `...`
- typecheck: `...`
- test: `...`
- build/run: `...`

## Memory maintenance
- Do not update memory docs unless explicitly requested.
- Explicit requests include phrases like:
  - `initialize project memory`
  - `update memory`
  - `update context`
  - `sync project docs`
  - `refresh repository memory`
```

## docs/ARCHITECTURE.md

```md
# Architecture

## Status
[implemented | partially implemented | proposed]

## Current structure
[repository-supported facts]

## Proposed structure
[only if still evolving; label clearly]

## Key flows
- request/data flow
- state flow
- background jobs or service interactions

## Boundaries and constraints
- what should stay stable
- what is fragile
- what should not be changed casually

## Open questions
- item
- item
```

## docs/PRODUCT.md

```md
# Product

## Confirmed goals
- [confirmed by user or existing docs]

## Target users
- [confirmed users or `to confirm`]

## Current scope
- [what this version is intended to include]

## Non-goals
- [explicitly not in scope]

## Acceptance criteria
- [how to judge this phase or MVP]

## Questions to confirm
- item
- item
```

## docs/DECISIONS.md

```md
# Decisions

## Accepted
### YYYY-MM-DD - [title]
- status: accepted
- decision: ...
- reason: ...
- impact: ...

## Proposed
### YYYY-MM-DD - [title]
- status: proposed
- decision: ...
- reason: ...
- impact: ...
- needs confirmation: yes
```

Rules:
- record only explicit decisions as accepted
- place unconfirmed suggestions under proposed
- do not invent historical reasons

## docs/PROGRESS.md

```md
# Progress

## Current stage
[empty | early | active | mature]

## Current focus
- [current iteration focus or active area]

## Done
- [implemented or confirmed]

## In progress
- [currently being worked on]

## Next
- [suggested or confirmed next steps; label clearly]

## Risks / unknowns
- item
- item
```

Rules:
- prefer facts for `Done`
- label `Next` as suggested unless explicitly confirmed by the user

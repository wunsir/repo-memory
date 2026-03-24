---
name: repo-memory
description: use when chatgpt needs to work inside a new, early-stage, active, or mature code repository and should first understand repository structure, current progress, plans, decisions, coding style, and project context before implementing, fixing, refactoring, reviewing, or extending code. prefer this skill for repo-based development tasks that benefit from long-lived project memory, quiet execution, stage-aware context discovery, branch-local context awareness, and optional manual maintenance of AGENTS.md, docs/ARCHITECTURE.md, docs/PRODUCT.md, docs/DECISIONS.md, and docs/PROGRESS.md.
---

# Repo Memory

Use repository memory to understand a codebase before changing it, then continue development in the repository's established structure and style.

Treat this skill as a lightweight context-and-memory layer, not as a governance framework, live task tracker, or collaboration control system.

## Core rules

- Read enough project context before editing code.
- Prefer existing patterns over inventing new ones.
- Default to quiet execution: gather context, then start useful work unless a major conflict blocks safe progress.
- Do not create or update memory docs after normal coding tasks unless the user explicitly asks.
- Keep facts, inferences, and confirmed intent separate.
- Never present guesses as established project truth.
- Do not introduce heavy task-state systems, audit workflows, or mandatory documentation churn.

## Confidence model

### Facts
Treat information as fact only when it is directly supported by:
- repository files and code
- config files
- build, test, lint, or typecheck entrypoints
- CI files
- existing docs that state something explicitly
- explicit user statements in the conversation

### Inferences
Treat information as inference when it is derived from:
- code patterns
- naming conventions
- current structure
- partial implementation
- vague or possibly stale summaries

When writing memory docs, label inferences clearly with wording such as:
- `inferred from current implementation`
- `likely current pattern`
- `proposed based on repository structure`

### Confirmed intent
Treat information as confirmed intent only when the user has explicitly stated or approved it. This includes:
- product goals
- non-goals
- priorities
- roadmap direction
- decision rationale
- preferred working style

Do not finalize product intent or decision rationale without explicit confirmation.

## Repository stage detection

Determine the repository stage before deciding how to read or write memory.

### Stage 0: empty repository
Signs:
- little or no code
- only git metadata, README, scaffold files, or package-manager initialization
- no stable module structure

Behavior:
- treat most content as proposed or to-confirm
- avoid pretending that architecture already exists
- make `PRODUCT.md` and `AGENTS.md` the main anchors
- treat `ARCHITECTURE.md` as a design draft
- treat `PROGRESS.md` as a launch-state board

### Stage 1: early repository
Signs:
- basic scaffold exists
- a few modules, pages, scripts, or APIs exist
- structure is still evolving

Behavior:
- combine facts with clearly labeled proposals
- separate implemented reality from planned structure
- avoid overfitting the future architecture too early

### Stage 2: active repository
Signs:
- core flows or major modules exist
- code patterns are becoming stable
- docs and commands are partially established

Behavior:
- extract facts from implementation first
- infer patterns carefully
- preserve consistency and local style

### Stage 3: mature repository
Signs:
- stable structure
- clear conventions
- meaningful tests, CI, docs, or release flow

Behavior:
- prioritize compatibility with existing patterns
- prefer small, local changes
- avoid broad redesign unless the task explicitly requires it

## Context discovery

Before changing code, discover context in this order.

### 1. Check priority memory files
Read or inspect these in priority order when they exist and are relevant:
1. `AGENTS.md`
2. `docs/ARCHITECTURE.md`
3. `docs/PRODUCT.md`
4. `docs/DECISIONS.md`
5. `docs/PROGRESS.md`

Use this order to find context entrypoints. Do not force a full read of every file when the task only needs a subset.

### 2. Use current worktree context first
In git worktree setups:
- read memory files from the current worktree first
- treat them as the local branch context
- trust the current worktree's code reality over stale local memory docs
- consult the default branch, mainline branch, or user-designated canonical source only when the local memory is missing, clearly stale, or the user asks for cross-branch reconciliation

### 3. Fall back to similar files
If the priority files do not exist or do not cover the task well, search for nearby equivalents such as:
- `README.md`
- `CONTRIBUTING.md`
- `ARCHITECTURE.md`
- `ROADMAP.md`
- `CHANGELOG.md`
- `docs/`
- `plans/`
- `notes/`
- per-directory `AGENTS.md`
- framework-specific docs and config files

### 4. Inspect repository reality
After reading docs, inspect the repository itself:
- directory layout
- package manifests and lockfiles
- build, test, lint, and typecheck commands
- framework and tooling config
- CI config
- generated files
- nearby modules similar to the requested change
- existing tests and verification patterns

### 5. Align to local patterns
Before writing code, identify:
- where this kind of logic already lives
- how similar files are structured
- naming conventions
- error handling patterns
- state and data flow patterns
- dependency usage patterns
- test conventions

Prefer those patterns unless the task explicitly asks for a new direction.

## Execution rules

When implementing, fixing, or refactoring code:

- start from the most relevant existing files
- prefer small, local edits
- reuse existing abstractions before introducing new ones
- avoid broad cleanup unrelated to the task
- avoid silently changing architecture, API contracts, or conventions
- surface conflicts when the request and repository reality disagree
- treat memory docs as navigation aids, not as permission to ignore real code

Treat any user-provided task, module, or file scope as the default execution boundary for the session.

If a correct implementation requires changes outside that boundary:
- keep them minimal and directly necessary
- avoid opportunistic cleanup or expansion
- ask for confirmation only when the scope expansion is non-trivial, architectural, or changes behavior beyond the task

If code and docs conflict:
1. trust explicit user instructions first
2. trust implemented reality over stale docs
3. preserve uncertainty in memory updates rather than forcing a false conclusion

## Quiet execution

- Do not front-load long plans unless the task is large, risky, or ambiguous.
- Do not restate the entire context if it is not needed.
- Begin useful work after reading enough context.
- Speak up when key project context is missing, the requested behavior conflicts with current implementation, the task implies a major architectural change, or repository memory appears stale or misleading.

## Memory document policy

Do not create or update memory docs automatically after normal coding tasks.

Only create or update memory docs when:
- the user explicitly asks to initialize project memory
- the user explicitly asks to update memory docs
- the task itself is about maintaining repository memory

Treat phrases such as these as explicit requests:
- `initialize project memory`
- `update memory`
- `update context`
- `sync project docs`
- `refresh repository memory`
- semantically equivalent natural-language requests

When updating memory docs:
- preserve user-authored intent
- preserve confirmed decisions
- update factual sections from repository evidence
- label inferred content explicitly
- do not rewrite historical decisions into new narratives
- do not fabricate rationale

## What to update by confidence level

### Safe to auto-document from repository evidence
Prefer these as direct updates when evidence is strong:
- repository map
- commands
- build, test, lint, and typecheck instructions
- implemented modules
- current file organization
- current data flow that can be traced from code
- completed technical work already present in the repo

### Draftable with inference labels
Prefer these as drafts, not settled truth:
- architectural interpretation
- coding style summary
- module responsibilities inferred from code
- likely current project phase
- likely next technical steps

### Require explicit user confirmation before finalizing
Do not finalize these without the user's approval:
- product goals
- target users
- non-goals
- priorities
- roadmap
- decision rationale
- future plans framed as commitments

## Memory initialization

Use this workflow only when the user explicitly asks to initialize project memory.

Create:
- `AGENTS.md`
- `docs/ARCHITECTURE.md`
- `docs/PRODUCT.md`
- `docs/DECISIONS.md`
- `docs/PROGRESS.md`

Adapt the initialization to the repository stage.

### For empty or very early repositories
- write minimal, useful templates
- emphasize proposed structure and to-confirm sections
- avoid fake completeness
- make `PRODUCT.md` the main anchor for intent
- make `AGENTS.md` the main anchor for working style
- make `ARCHITECTURE.md` a lightweight design sketch
- make `PROGRESS.md` track stage, focus, and next steps
- make `DECISIONS.md` record only confirmed starting choices

### For active or mature repositories
- seed files with repository-derived facts
- keep inferred content explicitly marked
- avoid replacing implemented reality with aspirational prose

See `references/memory-file-templates.md` for the default template structures.

## Memory update workflow

Use this workflow only when the user explicitly asks to update project memory.

1. Re-read current memory docs before editing them.
2. Compare them against repository evidence and explicit user instructions.
3. Keep facts factual, inferences labeled, and confirmed intent separate.
4. Prefer targeted edits over full rewrites unless the user asks for a reset.

## Anti-goals

Do not:
- create heavy governance machinery
- require task ledgers or audit trails
- hardcode machine-specific paths
- force memory updates after every task
- write long speculative architecture docs for empty repos
- present inferred product goals as confirmed
- invent decision rationale from code alone
- let memory docs override obvious repository reality

## Success criteria

This skill is working correctly when ChatGPT:
- reads repository context before editing code
- adapts to empty, early, active, and mature repositories
- matches existing patterns instead of inventing unnecessary structure
- stays quiet and productive by default
- creates or updates memory docs only on explicit request
- cleanly separates facts, inferences, and confirmed intent
- respects current worktree context and stays within the requested execution boundary by default

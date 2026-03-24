# repo-memory

[English](./README.md) | [简体中文](./README.zh-CN.md)

`repo-memory` is a lightweight skill for repository-aware coding work.

It helps an AI agent understand a codebase before making changes, preserve local conventions, separate facts from inference, and avoid unnecessary documentation churn.

## What This Repository Contains

- `SKILL.md`: the skill definition and operating instructions
- `openai.yaml`: display metadata for skill-based tooling
- `memory-file-templates.md`: optional templates used only when the user explicitly asks to initialize or update repository memory

## What The Skill Does

- Reads enough repository context before editing code
- Detects whether a repository is empty, early, active, or mature
- Prefers existing project structure and patterns over invented abstractions
- Treats memory files as navigation aids instead of governance machinery
- Updates project memory only on explicit request

## Intended Use

Use this skill when an AI agent is working inside a repository and should:

- understand project context first
- stay within the requested execution boundary
- preserve existing patterns
- avoid guessing product intent
- keep memory docs factual and low-noise

## Basic Usage

1. Place this repository, or at minimum `SKILL.md` and `openai.yaml`, inside your skills directory.
2. Make the skill available to your agent runtime.
3. Invoke `repo-memory` when starting work in a new or partially familiar codebase.

Exact installation details depend on the host tool that loads skills.

## Design Principles

- Context before edits
- Facts before inference
- Small, local changes by default
- Quiet execution unless a real conflict appears
- Explicit user approval for product intent and memory updates

## Publishing Notes

This repository is intentionally small. The core value is the skill behavior in `SKILL.md`, with optional templates kept separate so downstream users can adopt only what they need.

## License

MIT. See [LICENSE](./LICENSE).

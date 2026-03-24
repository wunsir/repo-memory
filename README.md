# repo-memory

[English](./README.md) | [简体中文](./README.zh-CN.md)

`repo-memory` is a lightweight skill that gives an AI agent durable repository context.

It is designed for long-running development in real codebases: understanding architecture and local conventions before editing, preserving continuity across sessions, and supporting parallel work across multiple windows or agents.

## Why Use It

- Keep repository context stable over long development cycles
- Help the agent read the codebase before making changes
- Preserve existing architecture, patterns, and coding style
- Reduce repeated re-explanation across sessions
- Make parallel development safer and more consistent

## Recommended Usage

For tools such as Codex, the best default is to give the repository URL directly to the AI agent and ask it to install the skill.

```text
Install the skill from https://github.com/<your-account>/repo-memory
```

Whether this works automatically depends on the host tool's skill installation support.

## What The Skill Does

- Reads enough repository context before editing code
- Detects whether a repository is empty, early, active, or mature
- Separates facts, inferences, and confirmed user intent
- Treats memory files as lightweight navigation, not heavy process
- Creates or updates memory docs only on explicit request

## Repository Contents

- `SKILL.md`: the core skill definition
- `openai.yaml`: skill metadata
- `memory-file-templates.md`: optional templates for memory initialization and updates

## License

MIT. See [LICENSE](./LICENSE).

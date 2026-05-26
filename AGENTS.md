# LLM Wiki Template

This project contains an Obsidian-compatible LLM Wiki template for building a project knowledge base with an LLM agent.

Use this file as the first routing note. Open only the detailed instruction needed for the current task.

## Activation

Before answering project-specific questions or ingesting sources, check whether the wiki is activated:

- Read `wiki/status.md`.
- If activation is marked as required, run the `activate` command first.
- During activation, ask the user for `Project name` and `Project description`.
- Do not invent brand, audience, services, contacts, or other facts beyond the provided name and description.

## First Read Order

1. For any project question: read `wiki/index.md`.
2. For current state, risks, or priorities: read `wiki/status.md`.
3. For wiki maintenance rules: read `_agent/structure.md`.
4. For a specific operation: read the matching file in `_agent/commands/`.

## Commands

- `activate` - initialize this template for a specific project. See `_agent/commands/activate.md`.
- `ingest` - process new files from `raw/`. See `_agent/commands/ingest.md`.
- `query` - answer a user question from the wiki. See `_agent/commands/query.md`.
- `audit` - check wiki health and repair issues. See `_agent/commands/audit.md`.
- `status` - summarize project/wiki state. See `_agent/commands/status.md`.
- `update` - update wiki from conversation or derived insight without a new raw file. See `_agent/commands/update.md`.

## Non-Negotiable Rules

- Do not modify original source files.
- Move processed originals from `raw/` to `sources/` unchanged.
- Rename originals only when needed for clarity, duplicate avoidance, or filesystem safety.
- Keep user-facing knowledge in `wiki/`; keep agent rules in `_agent/`.
- Read `wiki/index.md` before answering project questions.
- Open original files in `sources/` only when wiki pages and source notes are insufficient.
- Update `wiki/index.md`, `wiki/status.md`, and `wiki/log.md` after meaningful wiki changes.
- Use Obsidian wikilinks for internal navigation.

## Main Navigation

- [[wiki/index|Wiki Index]]
- [[wiki/status|Project Status]]
- [[wiki/00-overview/project-overview|Project Overview]]
- [[wiki/source-notes/source-index|Source Index]]

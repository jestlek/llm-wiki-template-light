# Command: activate

Use this command when the template has not yet been initialized for a specific project.

## Goal

Turn the generic LLM Wiki template into a project-specific knowledge base using only the project name and short description provided by the user.

## Required Inputs

Ask the user for both values if either is missing:

- `Project name` - the display name of the project.
- `Project description` - a short description in one to three sentences.

## Rules

- Do not invent brand identity, audience, services, contacts, pricing, legal details, or operating facts.
- Do not process files from `raw/` during activation unless the user explicitly asks for ingest.
- Preserve the existing folder structure.
- Keep all original source files unchanged.
- Use Obsidian wikilinks for internal navigation.

## Steps

1. Read `wiki/status.md` and confirm activation is required.
2. Collect `Project name` and `Project description`.
3. Update `wiki/status.md`:
   - set activation status to `complete`;
   - set the project name and description;
   - keep open questions for facts that are still unknown.
4. Update `wiki/00-overview/project-overview.md`:
   - set the project name and description;
   - add only the user-provided context.
5. Update `wiki/index.md` so the summary and overview link describe the activated project.
6. Append an activation entry to `wiki/log.md` using the standard log format.
7. Leave other topic pages as stubs unless the user provided explicit facts for them.

## Completion Checklist

- `wiki/status.md` says activation is complete.
- `wiki/00-overview/project-overview.md` contains the project name and description.
- `wiki/index.md` points to the activated project overview.
- `wiki/log.md` records the activation.
- No unsupported facts were added.

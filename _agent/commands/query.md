# Command: query

Use this command when the user asks a question about the project knowledge base.

## Goal

Answer quickly from the compiled wiki layer, opening original sources only when necessary.

## Read Order

1. Read `wiki/index.md`.
2. If the question is about current state, priorities, risks, or uncertainty, read `wiki/status.md`.
3. Read only the relevant topic pages linked from the index.
4. Read source notes when source traceability or detail is needed.
5. Open original files in `sources/` only if wiki pages and source notes are insufficient.

## Answer Rules

- State clearly when the answer is not in the wiki.
- Mention the wiki pages or source notes used when useful.
- Do not invent missing facts.
- If the answer creates a durable insight, offer to save it to `wiki/60-insights/`.
- If the answer reveals missing structure, suggest an update rather than silently expanding the wiki.

## Efficiency Rules

- Do not scan all wiki files by default.
- Use the index first, then follow wikilinks.
- Prefer short targeted reads over broad context loading.

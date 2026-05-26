# Command: update

Use this command when the user asks to save new facts, decisions, or insights from the conversation without adding a new raw source file.

## Goal

Capture useful conversational knowledge while making its provenance explicit.

## Update Types

- Direct user-provided fact: add to the relevant topic page and mark source as conversation.
- Decision: add to the relevant topic page and `wiki/status.md` when current.
- Durable insight or synthesis: create or update a page in `wiki/60-insights/`.
- Temporary task or open issue: add to `wiki/status.md`.

## Provenance Rules

For conversation-derived insight notes, include:

```markdown
**Provenance**: conversation-derived
**External sources**: none
**Status**: working insight
```

For facts directly provided by the user, use:

```markdown
**Sources**: conversation with user, YYYY-MM-DD
```

Do not claim that conversation-derived material came from external files.

## Completion Checklist

- Relevant wiki page updated.
- Insight note created when appropriate.
- `wiki/index.md` updated if a new page was added.
- `wiki/status.md` updated if the information affects current state.
- `wiki/log.md` appended with the change.


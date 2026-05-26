# Command: ingest

Use this command when the user asks to process new files from `raw/`.

## Goal

Convert raw source material into durable, linked wiki knowledge while preserving the original files unchanged.

## Steps

1. Inspect `raw/` and identify new user files. Ignore hidden placeholders and system files.
2. Process one source at a time unless the user asks for batch processing.
3. Read or extract the source content using the most reliable available tool for its format.
4. Move the original file from `raw/` to `sources/` unchanged.
5. Rename only when needed for clarity, duplicate avoidance, or filesystem safety.
6. Create a source note in `wiki/source-notes/`.
7. Update existing wiki pages with extracted facts, decisions, and context.
8. Create new wiki pages only when the information is stable and likely to be reused.
9. Use `wiki/60-insights/` for useful synthesized conclusions that are not direct source facts.
10. Update `wiki/index.md`, `wiki/status.md`, and `wiki/log.md`.

## Source Handling

- Do not edit source files.
- Do not summarize only; extract reusable facts and connect them to existing topics.
- If two sources conflict, preserve both claims and record the conflict in `wiki/status.md`.
- If extraction quality is uncertain, mark the source note as `needs-review`.

## Page Updates

- Topic pages should link to source notes, for example `[[source-notes/YYYY-MM-DD-service-brief]]`.
- Source notes should link to every wiki page they updated.
- Avoid creating many tiny pages from one source unless the concepts will be reused.

## Completion Checklist

- Original moved from `raw/` to `sources/`.
- Source note created or updated.
- Relevant topic pages updated.
- New pages linked from `wiki/index.md`.
- Status and log updated.

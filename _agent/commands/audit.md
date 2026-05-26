# Command: audit

Use this command when the user asks to check, lint, repair, or self-heal the wiki.

## Goal

Find structural issues, missing links, stale facts, and conflicts that make the wiki less reliable.

## Checks

- Files in `raw/` that have not been ingested.
- Wiki pages missing from `wiki/index.md`.
- Broken wikilinks.
- Orphan pages with no clear inbound navigation.
- Topic pages without source notes for factual claims.
- Source notes whose original files are missing from `sources/`.
- Contradictions between newer and older pages.
- Insights without provenance metadata.
- Missing updates to `wiki/status.md` or `wiki/log.md`.

## Repair Rules

- Fix clear structural issues directly when requested.
- Do not delete sources.
- Do not resolve factual conflicts by guessing.
- Record unresolved conflicts in `wiki/status.md`.
- Append audit results to `wiki/log.md`.

## Report Format

Return findings ordered by severity:

1. Critical issues that block trust or navigation.
2. Important inconsistencies or missing links.
3. Cleanup suggestions.

Mention what was fixed and what still needs user input.


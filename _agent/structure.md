# Wiki Structure Rules

This file explains the folder structure, page types, naming rules, and growth rules for this LLM Wiki.

## Root Folders

- `AGENTS.md` - short routing note for agents.
- `_agent/` - agent-only instructions, command playbooks, and structure rules.
- `raw/` - new unprocessed files added by the user.
- `sources/` - processed original files moved from `raw/` unchanged.
- `wiki/` - user-facing Markdown knowledge base for Obsidian and agents.
- `outputs/` - generated deliverables, such as HTML presentations or reports.

## Wiki Folders

- `wiki/index.md` - first file to read for any project question.
- `wiki/status.md` - current project state, open questions, risks, wiki health.
- `wiki/log.md` - chronological maintenance log.
- `wiki/00-overview/` - broad project summaries and durable context.
- `wiki/10-brand/` - visual identity, tone of voice, messaging rules.
- `wiki/20-audience/` - audience segments, personas, customer needs.
- `wiki/30-offers/` - services, products, advantages, contraindications.
- `wiki/40-operations/` - legal details, contacts, address, internal operations.
- `wiki/50-meetings/` - meeting notes, call transcripts, decisions.
- `wiki/60-insights/` - conversation-derived insights, hypotheses, synthesized conclusions.
- `wiki/source-notes/` - source passports that connect wiki facts to original files.

## Naming

- Use lowercase ASCII kebab-case for files and folders.
- Keep numbered wiki folders only for major user-facing knowledge areas.
- Do not number `source-notes/`; it is an evidence layer, not a main topic area.
- Prefer short durable page names, for example `brand-identity.md`, `services.md`, `legal-and-contacts.md`.

## Page Template

Use this structure for regular wiki pages:

```markdown
# Page Title

**Summary**: One or two short sentences.
**Status**: stub | active | needs-review
**Last updated**: YYYY-MM-DD
**Sources**: [[source-notes/source-index]] or specific source notes

---

Main content with short sections and wikilinks.

## Related Pages

- [[related/page]]
```

## Source Note Template

Use this structure for pages in `wiki/source-notes/`:

```markdown
# Source Title

**Original file**: `sources/file-name.ext`
**Ingested**: YYYY-MM-DD
**Source type**: pdf | docx | xlsx | txt | md | transcript | other
**Status**: processed | needs-review

## Summary

Short summary of the source.

## Key Facts

- Fact or claim extracted from the source.

## Updated Wiki Pages

- [[00-overview/project-overview]]

## Notes

Important extraction limits, uncertainties, or conflicts.
```

## Insight Note Template

Use this structure for pages in `wiki/60-insights/` when there is no new raw source:

```markdown
# Insight Title

**Summary**: One or two short sentences.
**Provenance**: conversation-derived
**External sources**: none
**Status**: working insight
**Last updated**: YYYY-MM-DD

## Insight

The conclusion, hypothesis, or useful synthesis.

## Related Evidence

- [[existing/wiki-page]]

## Related Pages

- [[related/page]]
```

If an insight is synthesized from existing wiki pages, link those pages under `Related Evidence`.

## Growth Rules

When new information does not fit the current structure:

1. First try to place it into the closest existing page or section.
2. If it is a single conclusion, hypothesis, or cross-topic observation, create an insight in `wiki/60-insights/`.
3. If it is a new stable project area, create a new numbered wiki folder such as `70-sales/`, `70-competitors/`, or `70-content/`.
4. After creating a new section, update `wiki/index.md` and this file.

The goal is simple growth: avoid premature taxonomy, but do not force important recurring topics into the wrong folder.

## Link Strategy

- Recommended Obsidian vault root: `wiki/`.
- Inside files under `wiki/`, use wikilinks relative to the `wiki/` folder, for example `[[10-brand/brand-identity]]`.
- Do not use `../` in wiki wikilinks.
- `wiki/index.md` links to hub pages and important current pages.
- Topic pages link to source notes for factual backing.
- Source notes link to original files and all updated wiki pages.
- Insights link to supporting wiki pages, not fake external sources.
- Open original files only when the compiled wiki layer is not enough.

---
name: adam-zotero-rate-papers
description: Rate Zotero paper items with auditable star-rating tags through Zotero Desktop, the local API or cli-bridge, and the Zotero plugin helpers. Use when the user asks Codex to scan a Zotero collection or library, classify literature value or priority, assign 1-5 star ratings, repair or normalize existing rating tags, prioritize items by rating, or produce an audit trail for Zotero rating decisions.
---

# Adam Zotero Rate Papers

## Overview

Use this skill to rate Zotero literature items safely and repeatably. It inventories the requested Zotero scope, applies a transparent rating rubric, writes star-rating tags only after evidence is recorded, and produces a report that can drive follow-on workflows such as PDF attachment, pdf2zh translation, or full-text summary generation.

Read `references/workflow.md` before changing a live Zotero library.

## Core Rules

- Work through Zotero Desktop using the local API or `http://127.0.0.1:23119/cli-bridge/eval`; verify Zotero is running before any write.
- Treat Zotero item keys as stable workflow identifiers. Do not confuse item keys with citation keys.
- Rate parent literature items, not child PDF attachments or notes.
- Use star tags as the rating store unless the user gives another convention.
- Normalize rating tags by removing prior rating tags for the same parent before adding the new rating tag.
- Keep existing topical tags, collection membership, attachments, and notes unchanged.
- Never infer a high rating from title alone when PDF metadata, abstract, DOI, tags, citation context, or collection context is available.
- Write an audit record for every item whose rating is added, changed, skipped, or left unchanged.
- If evidence is insufficient or a DOI/title conflict appears, skip the write and record the reason.

## Rating Tag Convention

Default tags, represented with Unicode escapes for Windows-safe skill validation:

```text
\u2B50
\u2B50\u2B50
\u2B50\u2B50\u2B50
\u2B50\u2B50\u2B50\u2B50
\u2B50\u2B50\u2B50\u2B50\u2B50
```

When writing to Zotero, decode these escapes to the actual star tags unless the user gives another rating convention. If ASCII-only output is required in reports, keep escaped or descriptive forms in the report while preserving the actual Zotero tags.

## Preferred Local Helpers

If the repository or workspace contains Zotero helper scripts for inventory, tagging, or cli-bridge writes, read them before writing new automation. Prefer small, auditable scripts that emit JSONL records.

For workflows that depend on PDF availability or full-text summaries, hand off to:

- `$adam-zotero-match-attach-pdfs` for missing original PDFs.
- `$adam-zotero-pdf2zh-translate` for bilingual PDF generation.
- `$adam-zotero-fulltext-summary` for reviewed Chinese full-text summary notes.

Do not log Zotero credentials, sync tokens, API keys, or private provider secrets.

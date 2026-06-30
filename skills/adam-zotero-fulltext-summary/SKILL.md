---
name: adam-zotero-fulltext-summary
description: Read original English full-text PDFs from Zotero, generate Chinese paper summaries from a fixed template, review them with a separate checker or explicit local checklist, and write the result as a Zotero child note titled "全文总结". Use when the user asks Codex to summarize Zotero papers, batch-process rated Zotero items with PDFs, create reviewed full-text notes, skip bilingual/pdf2zh attachments, prioritize 5-star then 4-star papers, or coordinate summary/review agents for Zotero literature workflows.
---

# Adam Zotero Fulltext Summary

## Overview

Use this skill to create reviewed Chinese full-text summary notes under Zotero parent items. It reads only the original English PDF, follows the user's fixed summary template, avoids bilingual or machine-translated PDFs, and writes a child note named exactly `全文总结`.

Read `references/workflow.md` before writing notes to a live Zotero library.

## Core Rules

- Use Zotero Desktop through the local API or `cli-bridge`; verify Zotero is running before reading or writing.
- Process items serially unless the user explicitly asks otherwise.
- Prioritize rated items in this order when no other scope is given: 5-star items first, then 4-star items.
- Select an original English PDF. Skip attachments whose title/path/filename indicates `PDF2zh`, bilingual output, translated output, `.compare.pdf`, or BabelDOC-generated content.
- Do not read bilingual PDFs for summary generation when an English original exists.
- Generate the summary in Chinese. Chineseize terms when natural; keep English abbreviations only when necessary or at first mention.
- Write the Zotero child note title exactly as `全文总结`.
- If an item already has a `全文总结` note, skip it unless the user asks to regenerate or update it.
- Review every summary before writing. Prefer a separate reviewer agent. If agents are unavailable, use the local review checklist and mark the report as locally reviewed.
- Record progress in JSONL so interrupted batches can resume without duplicate notes.

## Summary Template

Every note should include:

1. Basic information.
2. A fixed seven-field table:
   - research background
   - purpose and significance
   - feasibility analysis
   - research method
   - conclusions
   - innovation
   - technical highlights
3. Method/mechanism breakdown.
4. Experiment, simulation, or evaluation settings and key data.
5. Figure/table quick reading.
6. Limitations and future work.
7. One sentence suitable for a literature review.
8. Generation quality checklist.

Use headings in Chinese when writing the final Zotero note.

## Preferred Local Helpers

If a workspace contains a helper such as `zotero_summary_utils.py`, prefer using it for Markdown-to-Zotero HTML conversion, note writes, and progress logging. Read the helper before changing it.

For missing original PDFs, use `$adam-zotero-match-attach-pdfs` first. For bilingual translations, use `$adam-zotero-pdf2zh-translate`; bilingual PDFs are not summary sources.

Do not log API keys, provider tokens, Zotero credentials, or private personal data.

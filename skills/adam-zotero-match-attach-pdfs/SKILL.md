---
name: adam-zotero-match-attach-pdfs
description: Match newly downloaded academic PDF files to existing Zotero items that are missing readable full text, attach the correct original PDFs, and produce verification reports. Use when the user provides a folder of PDFs and asks Codex to identify which Zotero entries they belong to, fill missing Full Text PDF attachments, repair broken original-PDF paths without deleting old attachments, or prepare newly attached Zotero items for later pdf2zh translation.
---

# Adam Zotero Match Attach PDFs

## Overview

Use this skill to safely connect loose downloaded paper PDFs back to the correct Zotero parent items. The priority is precision: inspect PDF metadata/text, match DOI/title/authors/year, attach only when confident, and leave an audit trail.

Read `references/workflow.md` before acting on a real library.

## Core Rules

- Work against Zotero Desktop through the local API or cli-bridge; verify Zotero is running before changing anything.
- Recursively scan the user-provided PDF folder unless the user explicitly limits scope.
- Treat DOI exact matches as strongest evidence. Use normalized title, first-page text, authors, year, and venue to resolve ambiguous files.
- Never attach a PDF when DOI conflicts with the Zotero item.
- Avoid manual review when the PDF content is enough to decide, but do not guess under real ambiguity.
- Attach only one original full-text PDF per Zotero item unless the user asks otherwise.
- Use Zotero attachment title `Full Text PDF` for newly attached original PDFs.
- Do not delete old, broken, or duplicate Zotero attachments unless the user explicitly asks.
- Verify every attachment after import: source file exists, Zotero attachment file exists, SHA256 matches, and PDF page count is greater than zero.
- Write reports under a timestamped run directory and include successes, skipped items, ambiguous matches, and failures.

## Preferred Local Helpers

If `D:\zotero-pdf2zh\batch_missing_pdf_pdf2zh.py` or related Zotero helper scripts exist, prefer reading and adapting them instead of rebuilding the workflow from scratch. If the local helper is unavailable, implement the same workflow described in the reference file with PowerShell and Python.

Do not log API keys, Zotero sync credentials, or private tokens in manifests or final reports.

---
name: adam-zotero-pdf2zh-translate
description: Translate Zotero full-text PDF attachments into Chinese-English bilingual PDFs through the Zotero pdf2zh plugin/server, import generated bilingual PDFs back under the same Zotero items, and verify results. Use when the user asks to run pdf2zh on a Zotero collection, folder, selected items, newly attached PDFs, or the whole library, with serial or small parallel batches and DeepSeek translation settings.
---

# Adam Zotero PDF2zh Translate

## Overview

Use this skill to run Zotero pdf2zh translation batches safely and repeatably. It builds a Zotero queue, avoids re-translating existing bilingual/BabelDOC outputs, translates with the configured pdf2zh server, imports results back to Zotero, and produces a final audit report.

Read `references/workflow.md` before acting on a real library.

## Core Rules

- Precheck Zotero Desktop, the Zotero local API or cli-bridge, the pdf2zh server, the target translation service, and the output directory.
- Use `deepseek-v4-flash` by default unless the user explicitly requests another model.
- Never print API keys in logs, reports, manifests, or final answers.
- Treat existing readable bilingual attachments as complete. Do not translate them again.
- Exclude generated translation PDFs from the original-PDF selector. Check filename/title patterns and PDF metadata producer/creator containing `BabelDOC`.
- Prefer an attachment titled `Full Text PDF` as the original; otherwise choose the largest readable non-bilingual original PDF.
- Default to serial execution. Use concurrency 2 only when the user asks for speed or has already approved small parallelism; use concurrency 3 only after a successful small run.
- Import bilingual PDFs under the original Zotero parent item with the local bilingual-title convention, represented ASCII-safely as `PDF2zh \u53cc\u8bed\u5bf9\u7167 - <original item title>`.
- Re-read Zotero children after import because Attanger or Zotero may move/rename the file.
- Verify every success by file existence, page count, import SHA256, and Zotero attachment readability.

## Preferred Local Helpers

If `D:\zotero-pdf2zh\batch_pdf2zh_zotero.py` and `D:\zotero-pdf2zh\translate_zotero_collection_pdf2zh_parallel.py` exist, prefer reading and using them. Patch them when needed instead of retyping large automation code.

For missing-PDF workflows, use `$adam-zotero-match-attach-pdfs` first, then translate only the newly attached and verified originals.

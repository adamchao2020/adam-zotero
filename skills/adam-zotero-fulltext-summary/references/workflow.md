# Workflow: Create Zotero Full-Text Summary Notes

## Inputs

Expected user inputs:

- Zotero scope: selected item, collection, rating level, queue file, or whole library.
- Template preference, if different from the default.
- Review policy: reviewer agent required, local checklist allowed, or regenerate until pass.

Default behavior:

- Process 5-star items with original PDFs first.
- Then process 4-star items with original PDFs.
- Skip items that already have a child note titled `全文总结`.
- Work one item at a time.

## Precheck

1. Confirm Zotero Desktop is running.
2. Confirm the local Zotero API or `cli-bridge/eval` works.
3. Confirm PDF extraction/rendering tools are available, for example Zotero full-text index, PyMuPDF, pdfplumber, pypdf, or Poppler.
4. Confirm the output/progress directory.
5. Load or create a progress JSONL file.

Useful local API target:

```text
http://127.0.0.1:23119/cli-bridge/eval
```

Useful parent lookup pattern:

```javascript
const parent = await Zotero.Items.getByLibraryAndKeyAsync(1, itemKey);
```

## Queue Builder

For each parent item in scope:

1. Read item key, title, creators, year, DOI, rating tags, and child items.
2. Skip if a child note title equals `全文总结`.
3. Find readable original PDF candidates.
4. Exclude generated or bilingual PDFs:
   - title/path/filename contains `PDF2zh`
   - title/path/filename contains bilingual markers
   - filename ends with `.compare.pdf`
   - metadata producer/creator indicates BabelDOC
5. Prefer an attachment titled `Full Text PDF`.
6. Otherwise choose the most plausible original English PDF by title, metadata, page count, and file size.
7. Record skipped items with reasons.

## Read The Paper

For the selected original PDF:

1. Extract Zotero indexed full text when available.
2. If the index is weak or formulas/figures matter, copy the PDF to a temp path and render key pages.
3. Read the abstract, introduction, contributions, system/model section, method, experiment/simulation settings, figures/tables, results, conclusion, and limitations.
4. Preserve important numbers with units and conditions.
5. Distinguish real experiments from simulations, theoretical derivations, and surveys.

Do not summarize from the bilingual or translated PDF if an English original exists.

## Draft The Note

Write in Chinese with these quality constraints:

- Use natural Chinese for translatable concepts.
- Keep abbreviations only when necessary, and define them at first use.
- Avoid unnecessary Chinese-English mixing.
- State whether the paper is experimental, theoretical, simulation-based, or a review.
- Keep claims tied to paper evidence.
- Include key quantitative results, but do not invent missing numbers.
- If a table/figure result is unclear from extracted text, inspect the rendered page before writing it.

Required note title:

```text
全文总结
```

## Review Gate

Before writing to Zotero, review against:

- Accuracy: no fabricated results; no simulation described as hardware experiment.
- Template completeness: all required sections present.
- Quantitative fidelity: key parameters, units, and conditions retained.
- Chinese localization: natural Chinese wording; avoid needless mixed Chinese-English phrasing.
- Evidence separation: distinguish paper findings from the agent's own critique.
- Readability: useful as a standalone Zotero note.

Prefer sending the draft to a separate reviewer agent and requiring `PASS` or `PASS小修` before writing. If reviewer agents are unavailable after reasonable retries, perform the same checklist locally and record `reviewMode: local-checklist` in the progress log.

## Write The Zotero Note

1. Convert Markdown to Zotero-compatible HTML.
2. Read the parent item's child notes.
3. If `全文总结` exists, update only if the user requested regeneration; otherwise skip.
4. Create or update the child note under the parent item.
5. Save through Zotero transaction.
6. Re-read the note title and content length.
7. Append a JSONL progress entry.

Minimal cli-bridge write pattern:

```javascript
const parent = await Zotero.Items.getByLibraryAndKeyAsync(1, itemKey);
const note = new Zotero.Item('note');
note.libraryID = parent.libraryID;
note.parentID = parent.id;
note.setNote(noteHTML);
await note.saveTx();
```

When updating, search existing child notes by `getNoteTitle()` and match `全文总结`.

## Reports

Write at minimum:

- `summary-queue.json`
- `summary-progress.jsonl`
- `summary-review-log.jsonl`
- `summary-skipped.jsonl`
- `final-report.md`

Each progress record should include:

- timestamp
- parent item key
- selected attachment key
- note key
- rating stars
- title
- status
- reviewer agent or local review mode
- review result

## Failure Handling

- Attachment mismatch: stop for that item, record the mismatch, and do not write a note.
- No original PDF: skip and optionally hand off to `$adam-zotero-match-attach-pdfs`.
- Bilingual-only PDF: skip unless the user explicitly allows translated sources.
- PDF text extraction weak: render key pages and inspect visually.
- Reviewer fails: retry once or twice; if still unavailable and the user wants progress, perform local checklist review and record it explicitly.
- Zotero write failure: do not mark the item complete; record the error and continue only if the failure is item-specific.

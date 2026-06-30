# Workflow: Match Downloaded PDFs to Zotero Items

## Inputs

Expected user inputs:

- A PDF source folder, often something like `C:\Users\<user>\Downloads\ZoteroPaperDownload\...`.
- A Zotero scope: a collection name/key, a top-level folder, or the whole library.
- Optional policy: whether to auto-attach only high-confidence matches or continue inspecting medium-confidence PDFs until a decision is possible.

## Precheck

1. Confirm Zotero Desktop is running.
2. Confirm the Zotero local API or cli-bridge can evaluate JavaScript.
3. Confirm the source folder exists and contains readable `.pdf` files recursively.
4. Create a timestamped run directory, for example:

```text
D:\zotero-pdf2zh\batch-runs\attach-pdfs-<timestamp>\
```

5. Record precheck status without secrets.

## Inventory

Build two inventories:

- Source PDFs: path, filename, SHA256, page count, file size, metadata title/author, DOI candidates, first-page text, first 2-3 pages text when needed.
- Zotero candidates: parent item key/id/title/DOI/year/creators/collection path, readable original attachments, broken original attachments, existing bilingual/pdf2zh attachments.

A Zotero item is missing a readable original PDF when:

- it has no PDF attachment, or
- all original PDF attachments are missing/broken/unreadable, or
- existing PDFs are generated translations only, not originals.

Generated translation PDFs should not count as originals. Exclude attachments whose title/path/filename match pdf2zh output patterns such as `.compare.pdf`, `PDF2zh`, the local bilingual-title phrase represented as `\u53cc\u8bed\u5bf9\u7167`, or whose PDF producer/creator metadata contains `BabelDOC`.

## PDF Identification

Extract evidence in this order:

1. DOI from PDF text and metadata using a DOI regex.
2. Title from PDF metadata, first page, Crossref-like citation blocks, or article header.
3. Authors and year from first page.
4. Venue, publisher, arXiv id, IEEE/SPIE identifiers, or bibliography text.

Use real PDF text when filenames are suspicious. A filename that looks correct is not enough; wrong-content PDFs happen.

## Matching Policy

Use a conservative confidence ladder:

- High confidence: DOI exact match with no conflict; or title near-exact plus matching year/authors and no competing Zotero item.
- Medium confidence: title strong match but missing DOI or weak author/year evidence. Inspect more pages before attaching.
- Low confidence: weak title similarity, multiple possible Zotero items, DOI mismatch, or unrelated first-page content. Do not attach automatically.

Hard blockers:

- PDF DOI conflicts with Zotero DOI.
- PDF title/header clearly belongs to another paper.
- Same PDF matches multiple Zotero items with similar confidence.
- The file is a generated translation rather than an original paper.

## Attach

For each high-confidence match:

1. Import the PDF to the Zotero parent item with `Zotero.Attachments.importFromFile`.
2. Set attachment title to `Full Text PDF`.
3. Re-read Zotero children after import because plugins such as Attanger may move or rename files.
4. Verify SHA256(source) equals SHA256(imported attachment).
5. Verify imported file exists and page count is greater than zero.
6. Write one JSONL record to `auto-attached-originals.jsonl`.

Do not remove old broken attachments; record them in the report.

## Reports

Write at minimum:

- `source-pdf-inventory.jsonl`
- `zotero-missing-originals.jsonl`
- `match-manifest.jsonl`
- `auto-attached-originals.jsonl`
- `needs-review.md`
- `final-report.md`
- `final-report.json`

Reports should include item key, item title, DOI, source PDF path, new attachment key, verification results, skipped reason, and any ambiguity.

## Follow-On Translation

If the user also asked for bilingual translation, hand off only the successfully attached original PDFs to `$adam-zotero-pdf2zh-translate`. Do not translate ambiguous or wrong-content files.

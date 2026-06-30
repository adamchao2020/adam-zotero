# Workflow: Rate Zotero Papers

## Inputs

Expected user inputs:

- Zotero scope: collection name/key, selected item keys, search query, rating target, or whole library.
- Rating goal: priority for reading, relevance to a project, citation usefulness, PDF acquisition priority, or summary priority.
- Optional rubric overrides.

Default assumption: rate literature value for the user's current research project, not generic popularity.

## Precheck

1. Confirm Zotero Desktop is running.
2. Confirm the local API or cli-bridge works.
3. Confirm the requested scope exists and can be enumerated.
4. Create a timestamped run directory for reports.
5. Record the rating rubric and scope before any write.

Useful cli-bridge pattern:

```javascript
const item = await Zotero.Items.getByLibraryAndKeyAsync(1, itemKey);
```

Use the Zotero plugin helper when available for `status`, `inventory`, `search`, `children`, `fulltext`, and citation exports.

## Inventory

For each parent item in scope, collect:

- item key, title, item type, creators, year, DOI, URL, publication title
- collection path and existing tags
- existing child PDFs and notes
- full-text index status when relevant
- current rating tag, if any

Exclude child notes and attachments from the item list. They can provide evidence, but they should not receive ratings.

## Evidence Sources

Use the strongest available evidence:

1. DOI, venue, abstract, keywords, and item metadata.
2. Existing user tags and collection context.
3. Original English PDF title/abstract/conclusion when a PDF exists and the decision needs stronger evidence.
4. Existing notes, especially user-written relevance notes.
5. External search only when the user asks for current metrics or when metadata is insufficient.

Do not use generated bilingual PDFs as the primary evidence source when original English full text is available.

## Default Rubric

Use a 1-5 scale unless the user provides another rubric:

- 5 stars: central to the current research direction; high-priority for reading, summary, citation, or reproduction.
- 4 stars: clearly relevant and useful, but narrower, less central, or mainly supporting background/methods.
- 3 stars: related background, survey material, or optional supporting evidence.
- 2 stars: weakly related, duplicate-ish, outdated, or only useful for a narrow note.
- 1 star: low relevance, wrong field, poor fit, or likely not worth processing further.

When the task is "prioritize full-text summary", prefer items with original PDFs and strong relevance. Do not rate an item higher solely because a PDF exists.

## Write Policy

Before writing:

1. Determine the new rating.
2. Compare with existing rating tags.
3. Record evidence and rationale.
4. Remove only old rating tags from the default star-rating set.
5. Add the new rating tag.
6. Save the Zotero item in one transaction.
7. Re-read the item and verify the tag.

Do not remove topical tags, imported database tags, collection tags, bilingual PDF tags, or user notes.

## Reports

Write at minimum:

- `rating-precheck.json`
- `rating-inventory.jsonl`
- `rating-decisions.jsonl`
- `rating-write-results.jsonl`
- `needs-review.md`
- `final-report.md`

Each decision record should include:

- item key and title
- previous rating
- new rating
- evidence fields used
- one-sentence rationale
- write status or skip reason

## Follow-On Queues

After rating, optionally build derived queues:

- 5-star items with original PDFs and no `全文总结` note
- 4-star items with original PDFs and no `全文总结` note
- highly rated items missing original PDFs
- highly rated items missing bilingual pdf2zh attachments

Never start a follow-on write workflow unless the user asked for it.

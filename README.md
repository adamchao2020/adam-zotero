# adam-zotero

Personal Codex skills for repeatable Zotero literature-library maintenance.

## Skills

- `adam-zotero-match-attach-pdfs`: match loose downloaded academic PDFs to Zotero items that are missing readable full text, attach the correct original PDFs, and verify the import.
- `adam-zotero-pdf2zh-translate`: translate Zotero full-text PDFs through the Zotero pdf2zh plugin/server, import bilingual PDFs back to Zotero, and verify final attachments.
- `adam-zotero-rate-papers`: rate Zotero literature items with auditable 1-5 star tags through Zotero Desktop, the local API, or cli-bridge.
- `adam-zotero-fulltext-summary`: read original English Zotero PDFs, create reviewed Chinese `全文总结` notes, and write them under the corresponding parent items.

## Install

Copy the skill folders into your Codex skills directory:

```powershell
$SkillRoot = "$HOME\.codex\skills"
Copy-Item -Recurse -Force ".\skills\adam-zotero-match-attach-pdfs" $SkillRoot
Copy-Item -Recurse -Force ".\skills\adam-zotero-pdf2zh-translate" $SkillRoot
Copy-Item -Recurse -Force ".\skills\adam-zotero-rate-papers" $SkillRoot
Copy-Item -Recurse -Force ".\skills\adam-zotero-fulltext-summary" $SkillRoot
```

Restart Codex or start a new thread so the skills are discoverable.

## Safety Notes

- Keep Zotero Desktop running before using either workflow.
- Do not commit API keys, Zotero credentials, or provider tokens.
- Do not delete Zotero attachments automatically; record broken or duplicate attachments in reports unless the user explicitly asks for cleanup.
- For pdf2zh batches, default to serial execution or concurrency 2. Increase only after a small successful test.
- For full-text summaries, default to original English PDFs only; skip bilingual/pdf2zh PDFs as summary sources unless explicitly allowed.
- For ratings and summaries, keep JSONL audit logs so interrupted batches can resume without duplicate writes.

## Local Helper Convention

These skills are designed to work well with helper scripts under:

```text
D:\zotero-pdf2zh\
```

If those scripts are absent, the skills still describe the required workflow and validation policy.

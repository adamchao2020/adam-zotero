# adam-zotero

[中文](README.md) | English

`adam-zotero` is a set of Codex skills for repeatable Zotero 9 literature-library maintenance. It turns common library tasks into auditable, resumable workflows: matching downloaded PDFs to Zotero items, running pdf2zh bilingual translation, rating papers, and writing reviewed Chinese full-text summary notes under the corresponding Zotero items.

This repository is not a standalone Zotero plugin. It provides Codex skills. Before using them, prepare Zotero Desktop, enable local communication, and install the Zotero-side plugins or bridge tools required by the workflows you want to run.

## What It Does

- `adam-zotero-match-attach-pdfs`: match loose academic PDFs to Zotero items missing readable original full text, attach the correct PDFs, and verify the imports.
- `adam-zotero-pdf2zh-translate`: call a Zotero pdf2zh plugin/server to generate bilingual Chinese-English PDFs and import them back under the same parent items.
- `adam-zotero-rate-papers`: assign auditable 1-5 star tags to Zotero parent literature items according to your current research priority.
- `adam-zotero-fulltext-summary`: read only the original English PDF, draft a Chinese `全文总结` note, review it, and write it under the matching Zotero parent item.

Recommended order:

```text
attach original PDFs -> optionally run pdf2zh -> rate papers -> summarize 5-star/4-star papers first
```

## Use Cases

- Your Zotero library has many metadata-only items and you want to attach original PDFs.
- You already have English PDFs and want bilingual comparison PDFs for reading.
- You want a research-priority rating layer over your Zotero library.
- You want every important paper to contain a consistent Chinese full-text summary note for literature reviews, thesis writing, and related-work drafting.

## Prerequisites

### Required

- Zotero Desktop 9. Zotero 9 was released on 2026-04-10; see the official [Zotero changelog](https://www.zotero.org/support/changelog).
- Codex or another local-agent environment that supports local skills.
- Windows PowerShell, Git, and a local shell with file-system access.
- Zotero Local API. Zotero exposes a local API at `localhost:23119/api/`; see the [Zotero Web API documentation](https://www.zotero.org/support/dev/web_api/v3/basics).

### Zotero Settings

1. Open Zotero Desktop.
2. Go to `Settings/Preferences -> Advanced`.
3. Enable `Allow other applications on this computer to communicate with Zotero`.
4. If local connection fails, open Config Editor and check:
   - `extensions.zotero.httpServer.enabled` is `true`
   - `extensions.zotero.httpServer.port` is `23119`

### Install By Workflow

| Component | Required? | Purpose |
| --- | --- | --- |
| Zotero Local API | Required | Read items, attachments, tags, collections, and indexed full text |
| Zotero JS bridge / cli-bridge | Required for write workflows | Write tags, notes, and attachments from a local agent |
| [zotero-pdf2zh](https://github.com/guaguastandup/zotero-pdf2zh) | Required for translation | Generate bilingual Chinese-English PDFs |
| [Better BibTeX](https://retorque.re/zotero-better-bibtex/installation/) | Optional | Stable citation keys and BibTeX export |
| [Translate for Zotero](https://github.com/windingwind/zotero-pdf-translate) | Optional | Interactive text/annotation translation while reading; not the batch bilingual-PDF path used here |
| Attachment managers such as Attanger | Optional | If installed, the skills re-read child attachments after imports because paths may be moved or renamed |

Most Zotero plugins are installed from `.xpi` files: in Zotero, open `Tools -> Plugins`, click the gear icon, choose `Install Plugin From File...`, and select the downloaded `.xpi`.

## Install adam-zotero Skills

```powershell
git clone https://github.com/adamchao2020/adam-zotero.git
cd adam-zotero

$SkillRoot = "$HOME\.codex\skills"
New-Item -ItemType Directory -Force $SkillRoot | Out-Null
Copy-Item -Recurse -Force ".\skills\adam-zotero-match-attach-pdfs" $SkillRoot
Copy-Item -Recurse -Force ".\skills\adam-zotero-pdf2zh-translate" $SkillRoot
Copy-Item -Recurse -Force ".\skills\adam-zotero-rate-papers" $SkillRoot
Copy-Item -Recurse -Force ".\skills\adam-zotero-fulltext-summary" $SkillRoot
```

Restart Codex, or start a new Codex thread, so the skills can be discovered.

Verify the local copy:

```powershell
Get-ChildItem "$HOME\.codex\skills" -Directory | Where-Object Name -like "adam-zotero-*"
```

## Quick Start

Keep Zotero Desktop running, then ask Codex to use one of the skills:

```text
Use $adam-zotero-rate-papers to scan the current Zotero collection and rate papers from 1 to 5 stars for my current research project. First generate a rating report only; do not write tags yet.
```

```text
Use $adam-zotero-fulltext-summary to process all 5-star Zotero papers that have an original English PDF and do not already have a "全文总结" note. Work one item at a time, review each summary, and then write it under the parent item.
```

```text
Use $adam-zotero-match-attach-pdfs to match PDFs from D:\Downloads\papers to Zotero items that are missing original full text. Auto-attach only high-confidence matches and write ambiguous cases to needs-review.
```

```text
Use $adam-zotero-pdf2zh-translate to run pdf2zh for the newly attached original PDFs. Process serially and import each bilingual PDF back under the same Zotero parent item.
```

## Full-Text Summary Template

`adam-zotero-fulltext-summary` creates a Zotero child note titled exactly `全文总结`. The note is written in Chinese and should avoid unnecessary Chinese-English mixing. Each summary includes at least:

1. Basic information.
2. A seven-field table: research background, purpose and significance, feasibility analysis, research method, conclusions, innovation, and technical highlights.
3. Method or mechanism breakdown.
4. Experiment, simulation, or evaluation settings and key data.
5. Figure/table quick reading.
6. Limitations and future work.
7. One sentence suitable for a literature review.
8. Generation quality checklist.

By default, summaries are generated only from the original English PDF. PDFs whose title, filename, path, or metadata indicates `PDF2zh`, bilingual output, `.compare.pdf`, BabelDOC, or another translation product are excluded as summary sources.

## Safety Rules

- Batch workflows process items sequentially by default.
- Write operations record inventory, queue, decision, review, and result logs.
- Existing `全文总结` notes are skipped unless you explicitly ask to regenerate them.
- Old, broken, or duplicate attachments are not deleted automatically.
- API keys, Zotero credentials, and translation-service tokens must never be written to logs, reports, or commits.
- Bilingual PDFs are reading outputs, not summary sources, unless you explicitly override this policy.

## Detailed Tutorials

- [Chinese tutorial](docs/tutorial-zh-CN.md)
- [English tutorial](docs/tutorial-en.md)

## References

- [Zotero 9 changelog](https://www.zotero.org/support/changelog)
- [Zotero Web API / Local API](https://www.zotero.org/support/dev/web_api/v3/basics)
- [zotero-pdf2zh](https://github.com/guaguastandup/zotero-pdf2zh)
- [Better BibTeX installation](https://retorque.re/zotero-better-bibtex/installation/)
- [Translate for Zotero](https://github.com/windingwind/zotero-pdf-translate)

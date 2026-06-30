# adam-zotero Detailed Tutorial

This guide is for users who want Codex to help maintain a Zotero literature library. It walks through environment setup, skill installation, a small safe test, common workflows, and troubleshooting.

## 1. Workflow Overview

`adam-zotero` contains four independent skills:

| Skill | Main Output | Use When |
| --- | --- | --- |
| `adam-zotero-match-attach-pdfs` | Original PDF attachments and matching reports | Zotero items have metadata but no readable PDFs |
| `adam-zotero-pdf2zh-translate` | Bilingual Chinese-English PDFs and translation reports | Original English PDFs exist and you want bilingual reading files |
| `adam-zotero-rate-papers` | 1-5 star tags and rating rationale | You want to prioritize papers for a current research project |
| `adam-zotero-fulltext-summary` | Zotero child notes titled `全文总结` | You want reviewed Chinese full-text summaries inside Zotero |

Run a 1-3 paper test before processing a full collection or library.

## 2. Install Zotero 9

1. Download and install Zotero Desktop from the Zotero website.
2. Open Zotero and confirm that you are on Zotero 9 or newer.
3. Keep Zotero running while Codex reads or writes the local library.

The official Zotero 9 release and patch history is available in the [Zotero changelog](https://www.zotero.org/support/changelog).

## 3. Enable Local Communication

Zotero exposes a local API at `localhost:23119/api/`. To enable local access:

1. Open Zotero.
2. Go to `Settings/Preferences -> Advanced`.
3. Enable `Allow other applications on this computer to communicate with Zotero`.
4. Restart Zotero.

If Codex cannot connect, check the advanced config editor:

1. Open Zotero's Config Editor.
2. Search `extensions.zotero.httpServer.enabled` and make sure it is `true`.
3. Search `extensions.zotero.httpServer.port` and make sure it is `23119`.

Quick PowerShell port check:

```powershell
Test-NetConnection 127.0.0.1 -Port 23119
```

If `TcpTestSucceeded` is `True`, the local Zotero port is open. This only verifies the base local API. Write workflows also need a JS bridge or cli-bridge.

## 4. Install Zotero Plugins and Local Bridges

### 4.1 General Zotero Plugin Installation

Most Zotero plugins are distributed as `.xpi` files:

1. Download the `.xpi` from the plugin release page.
2. In Zotero, open `Tools -> Plugins`.
3. Click the gear icon in the top-right corner.
4. Choose `Install Plugin From File...`.
5. Select the downloaded `.xpi`.
6. Restart Zotero if prompted.

If you download an `.xpi` in Firefox, right-click the link and save the file. A normal left-click can make Firefox try to install it as a browser extension.

### 4.2 Writes Need a JS Bridge / cli-bridge

Zotero's local API is excellent for reading items, tags, attachments, and indexed full text. Write workflows in this repository, such as adding star tags, creating `全文总结` notes, and importing PDF attachments, need a local bridge that can run controlled JavaScript inside Zotero Desktop.

The workflow files use this default endpoint name:

```text
http://127.0.0.1:23119/cli-bridge/eval
```

You can use your existing Zotero JS bridge / cli-bridge plugin, or replace it with an equivalent local write tool. The important requirements are:

- Writes happen locally inside Zotero Desktop.
- Zotero databases or credentials are not uploaded to a remote service.
- The bridge can find parent items by Zotero item key.
- The bridge can add tags, create child notes, and import attachments.
- Every write can be verified by re-reading the Zotero item.

If your bridge endpoint is not `cli-bridge/eval`, tell Codex the endpoint and invocation format before running write workflows.

### 4.3 pdf2zh Translation Plugin

To run `adam-zotero-pdf2zh-translate`, install and configure [zotero-pdf2zh](https://github.com/guaguastandup/zotero-pdf2zh) or an equivalent pdf2zh/BabelDOC service.

Typical setup:

1. Install the Zotero-side pdf2zh `.xpi` plugin.
2. Install and start the local pdf2zh server.
3. Configure the translation provider and API key.
4. Manually translate one paper first.
5. Confirm the bilingual PDF appears in Zotero and logs do not print the API key.

In this project, bilingual PDFs are reading outputs, not summary sources. `adam-zotero-fulltext-summary` still reads the original English PDF by default.

### 4.4 Better BibTeX Is Optional

Install [Better BibTeX](https://retorque.re/zotero-better-bibtex/installation/) if you need stable citation keys, BibTeX export, or LaTeX/Markdown writing workflows.

Better BibTeX is not required by `adam-zotero`. Zotero item keys are enough for the internal workflow identity.

## 5. Install Codex Skills

Open PowerShell:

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

Verify:

```powershell
Get-ChildItem "$HOME\.codex\skills" -Directory | Where-Object Name -like "adam-zotero-*"
```

Restart Codex, or start a new Codex thread.

## 6. First Safe Test

Do not start with the whole library. Recommended test:

1. Create a Zotero collection such as `adam-zotero-test`.
2. Add 1-3 papers you know well.
3. Make sure at least one item has an original English PDF.
4. If testing translation, manually confirm that the pdf2zh server can translate one paper.
5. If testing writes, confirm that your JS bridge / cli-bridge is available.

Start with a read-only report:

```text
Use $adam-zotero-rate-papers to scan the Zotero collection adam-zotero-test. Generate a rating inventory and suggested ratings only. Do not write tags yet.
```

If the report looks correct, allow writes:

```text
Continue the previous task and write star-rating tags for adam-zotero-test. Re-read each Zotero item after writing to verify the tag.
```

Test full-text summary writing:

```text
Use $adam-zotero-fulltext-summary to process only the first item in adam-zotero-test that has an original English PDF and no "全文总结" note. Generate the Chinese full-text summary, review it, and write it as a Zotero child note.
```

## 7. Prompt Examples

### 7.1 Attach Missing PDFs

```text
Use $adam-zotero-match-attach-pdfs to match PDFs in D:\Downloads\ZoteroPaperDownload to Zotero items in the collection "Paper 1" that are missing original English PDFs.
Auto-attach only high-confidence matches. Write DOI conflicts, title mismatches, and multi-candidate cases to needs-review. Do not guess.
```

### 7.2 Run pdf2zh Translation

```text
Use $adam-zotero-pdf2zh-translate to process Zotero items in "Paper 1" that have a Full Text PDF but no PDF2zh bilingual attachment.
Run serially. After each translation, import the bilingual PDF under the original parent item and verify file existence, page count, SHA256, and Zotero readability.
```

### 7.3 Rate Papers

```text
Use $adam-zotero-rate-papers to rate papers in the Zotero collection "Paper 1" from 1 to 5 stars for my research topic: UAV free-space optical communication, PAT, pointing-angle disturbance modeling, and link stability.
Use title, abstract, keywords, existing tags, and the PDF abstract/conclusion before rating. Do not judge from title alone.
Write one-sentence rationale for each rating and produce JSONL audit logs.
```

### 7.4 Generate Full-Text Summaries

```text
Use $adam-zotero-fulltext-summary to process all 5-star Zotero papers that have an original English PDF and do not already have a "全文总结" note.
Work one item at a time. Read only the original English PDF, not PDF2zh or bilingual PDFs.
The summary must be in Chinese, with natural Chinese terminology and minimal unnecessary Chinese-English mixing.
After drafting each summary, have a reviewer check accuracy, template completeness, key numbers, Chinese localization, and hallucination risk before writing to Zotero.
```

### 7.5 Move From 5-Star to 4-Star Papers

```text
Re-check all 5-star papers. If any have an original English PDF and no "全文总结" note, finish them first.
If all 5-star papers are done, start 4-star papers. Keep serial execution and review logs.
```

## 8. Reports and Logs

Create a timestamped run directory for each batch, for example:

```text
D:\zotero-pdf2zh\batch-runs\summary-2026-06-30-1530\
```

Common files:

- `precheck.json`: Zotero, bridge, folder, and plugin status.
- `inventory.jsonl`: candidate items and attachments.
- `queue.json`: actual processing queue.
- `progress.jsonl`: per-item status.
- `review-log.jsonl`: reviewer comments and pass/fail state.
- `skipped.jsonl`: skipped items and reasons.
- `final-report.md`: human-readable final report.

These logs support resumable batches and help diagnose wrong-paper matches, duplicate notes, and failed writes.

## 9. Full-Text Summary Quality Checklist

Before writing a `全文总结` note, check:

- The source was the original English PDF.
- No PDF2zh, bilingual, or `.compare.pdf` file was used as the summary source.
- The seven required fields are complete: research background, purpose and significance, feasibility analysis, research method, conclusions, innovation, and technical highlights.
- Experiments, simulations, theory, and review-paper content are distinguished correctly.
- Key numbers, units, and conditions come from the paper.
- The Chinese prose is natural, and translatable terms are Chineseized where appropriate.
- Unnecessary Chinese-English mixing is avoided.
- Paper claims are separated from the agent's critique.
- The note is useful as a long-term Zotero research note.

## 10. Troubleshooting

### Port 23119 Is Closed

- Make sure Zotero Desktop is running.
- Enable `Allow other applications on this computer to communicate with Zotero`.
- Check firewall or security software.
- Restart Zotero.

### The Local API Reads But Writes Fail

That is expected when no write bridge is installed. Star tags, notes, and attachments generally need a JS bridge / cli-bridge or equivalent Zotero write tool.

### Codex Cannot Find the Skills

- Confirm the skill folders are under `$HOME\.codex\skills`.
- Confirm every skill folder contains `SKILL.md`.
- Restart Codex or start a new thread.

### Summaries Mix Too Much English and Chinese

Add this instruction to the prompt:

```text
Use natural Chinese. Apart from common abbreviations and first mentions of paper-specific terms, avoid unnecessary Chinese-English mixing. Treat this as a hard review criterion.
```

`adam-zotero-fulltext-summary` already includes Chinese localization in its review gate.

### A Paper Already Has a `全文总结` Note

The default behavior is to skip it, so manually edited notes are not overwritten. Explicitly ask to regenerate or update existing notes if needed.

### Can Bilingual PDFs Be Used as Summary Sources?

Not by default. Bilingual PDFs may contain machine-translation errors, encoding issues, or layout artifacts. Use the original English PDF. Only override this when no original exists and you accept the risk.

## 11. Sharing Recommendations

When sharing this project, explain:

- It is a Codex skills repository, not a Zotero plugin.
- Zotero Desktop must be installed and local communication must be enabled.
- Zotero writes require a local JS bridge / cli-bridge.
- pdf2zh translation requires separate zotero-pdf2zh setup.
- Always test on a small collection before batch writes.
- Never commit API keys, Zotero credentials, or translation-service tokens.

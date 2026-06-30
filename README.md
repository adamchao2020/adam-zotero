# adam-zotero

中文 | [English](README.en.md)

`adam-zotero` 是一组面向 Zotero 9 和 Codex 的个人文献库自动化 skills。它把常见的 Zotero 维护任务拆成可复用、可审计、可恢复的工作流：匹配并补全文献 PDF、运行 pdf2zh 双语翻译、给论文打星级、读取英文原文 PDF 并写入中文全文总结笔记。

这个项目不是一个单独的 Zotero 插件，而是一套 Codex skills。你需要先在本机装好 Zotero Desktop、打开本地通信能力，并按需要安装 Zotero 侧插件或本地桥接工具，然后让 Codex 按这些 skills 的流程操作 Zotero。

## 能做什么

- `adam-zotero-match-attach-pdfs`：把下载文件夹中的论文 PDF 精确匹配到 Zotero 条目，补全缺失的英文原文 PDF，并生成校验报告。
- `adam-zotero-pdf2zh-translate`：调用 Zotero pdf2zh 插件或服务，把英文原文 PDF 翻译成中英双语对照 PDF，再导回同一个 Zotero 条目。
- `adam-zotero-rate-papers`：按照当前研究主题给 Zotero 论文条目打 1-5 星标签，保留每条评级依据和写入记录。
- `adam-zotero-fulltext-summary`：只读取英文原文 PDF，生成中文 `全文总结` 笔记，逐篇审查后写入对应 Zotero 条目。

推荐处理顺序：

```text
补原文 PDF -> 可选 pdf2zh 双语翻译 -> 论文评级 -> 5 星/4 星优先生成全文总结
```

## 适用场景

- Zotero 文献库里有很多条目缺少 PDF，希望批量补全文。
- 已经有英文原文 PDF，希望批量生成双语对照 PDF。
- 希望给文献库按研究相关性打星级，后续优先阅读和总结。
- 希望每篇论文下都有结构统一的中文全文总结笔记，便于写综述、开题、论文引言和相关工作。

## 前置要求

### 必需

- Zotero Desktop 9。Zotero 9 已于 2026-04-10 发布，官方变更记录见 [Zotero changelog](https://www.zotero.org/support/changelog)。
- Codex 或兼容本地 skills 的智能体环境。
- Windows PowerShell、Git，以及可以读写本机文件的终端环境。
- Zotero 本地 API：Zotero 官方本地 API 暴露在 `localhost:23119/api/`，见 [Zotero Web API documentation](https://www.zotero.org/support/dev/web_api/v3/basics)。

### Zotero 里需要提前设置

1. 打开 Zotero Desktop。
2. 进入 `Settings/Preferences -> Advanced`。
3. 勾选 `Allow other applications on this computer to communicate with Zotero`。
4. 如果连接失败，到 Config Editor 确认：
   - `extensions.zotero.httpServer.enabled` 为 `true`
   - `extensions.zotero.httpServer.port` 为 `23119`

### 按工作流选择安装

| 组件 | 是否必需 | 用途 |
| --- | --- | --- |
| Zotero local API | 必需 | Codex 读取条目、附件、标签、全文索引等基础信息 |
| Zotero JS bridge / cli-bridge | 写入类工作流需要 | 给条目打星、添加笔记、导入附件等 Zotero 写操作 |
| [zotero-pdf2zh](https://github.com/guaguastandup/zotero-pdf2zh) | 翻译工作流需要 | 批量生成中英双语对照 PDF |
| [Better BibTeX](https://retorque.re/zotero-better-bibtex/installation/) | 可选 | 需要稳定 citation key 或 BibTeX 导出时安装 |
| [Translate for Zotero](https://github.com/windingwind/zotero-pdf-translate) | 可选 | 适合人工阅读时划词/批注翻译，不是本项目的批量双语 PDF 主流程 |
| Attanger 等附件管理插件 | 可选 | 如果你用它移动/重命名附件，本项目会在导入后重新读取 Zotero 子项确认路径 |

Zotero 插件通常以 `.xpi` 文件安装：在 Zotero 中进入 `Tools -> Plugins`，点击右上角齿轮，选择 `Install Plugin From File...`，然后选择下载好的 `.xpi` 文件。

## 安装 adam-zotero skills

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

安装后重启 Codex，或新开一个 Codex 线程，让 skills 被重新发现。

验证本机是否已经复制成功：

```powershell
Get-ChildItem "$HOME\.codex\skills" -Directory | Where-Object Name -like "adam-zotero-*"
```

## 快速开始

先确认 Zotero 正在运行，然后在 Codex 中用自然语言调用对应 skill：

```text
使用 $adam-zotero-rate-papers，扫描我的 Zotero 里当前集合，按我的小论文方向给论文打 1-5 星，先只生成评级报告，不写入。
```

```text
使用 $adam-zotero-fulltext-summary，处理 Zotero 中所有 5 星、有英文原文 PDF、且没有“全文总结”笔记的论文。每次只处理一篇，生成后先审查，再写入对应条目。
```

```text
使用 $adam-zotero-match-attach-pdfs，把 D:\Downloads\papers 里的 PDF 匹配到 Zotero 中缺少原文 PDF 的条目。只自动导入高置信匹配，其他写入 needs-review。
```

```text
使用 $adam-zotero-pdf2zh-translate，对刚刚补全原文 PDF 的条目运行 pdf2zh 双语翻译。串行执行，完成后把双语 PDF 导入原条目。
```

## 全文总结模板

`adam-zotero-fulltext-summary` 默认生成标题为 `全文总结` 的 Zotero 子笔记，正文使用中文，并尽量避免不必要的中英文混杂。每篇至少包含：

1. 基本信息。
2. 七字段表格：研究背景、目的意义、可行性分析、研究方法、研究结论、创新点、技术亮点。
3. 方法或机制拆解。
4. 实验、仿真或评估设置与关键数据。
5. 图表速读。
6. 局限性与未来工作。
7. 可直接放入综述的一句话。
8. 生成质量检查清单。

默认只读取英文原文 PDF。文件名、标题或元数据中包含 `PDF2zh`、双语对照、`.compare.pdf`、BabelDOC 等迹象的 PDF 会被排除，避免从机器翻译 PDF 里总结导致乱码或偏差。

## 安全原则

- 所有批量任务默认逐条顺序执行，不并行写 Zotero。
- 写入 Zotero 前先做 inventory、queue、decision、review 等记录。
- 对已有 `全文总结` 的条目默认跳过，除非你明确要求重写。
- 不自动删除旧附件、坏附件或重复附件，只记录到报告。
- 不在日志、报告或提交中写入 API key、Zotero 凭据、翻译服务 token。
- 翻译和总结优先使用英文原文 PDF，双语 PDF 只作为阅读成果，不作为总结来源。

## 详细教程

- [中文详细教程](docs/tutorial-zh-CN.md)
- [English tutorial](docs/tutorial-en.md)

## 参考链接

- [Zotero 9 changelog](https://www.zotero.org/support/changelog)
- [Zotero Web API / Local API](https://www.zotero.org/support/dev/web_api/v3/basics)
- [zotero-pdf2zh](https://github.com/guaguastandup/zotero-pdf2zh)
- [Better BibTeX installation](https://retorque.re/zotero-better-bibtex/installation/)
- [Translate for Zotero](https://github.com/windingwind/zotero-pdf-translate)

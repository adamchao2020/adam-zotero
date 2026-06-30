# adam-zotero 中文详细教程

本教程面向想把 Zotero 文献库交给 Codex 协助维护的用户。目标是让另一个人拿到这个仓库后，可以按步骤完成环境准备、skill 安装、小规模测试、批量处理和故障排查。

## 1. 工作流总览

`adam-zotero` 把 Zotero 自动化拆成四个独立 skill：

| Skill | 主要产物 | 适合什么时候用 |
| --- | --- | --- |
| `adam-zotero-match-attach-pdfs` | Zotero 原文 PDF 附件、匹配报告 | Zotero 条目有元数据但缺 PDF |
| `adam-zotero-pdf2zh-translate` | 中英双语对照 PDF、翻译报告 | 已有英文原文 PDF，希望生成双语阅读材料 |
| `adam-zotero-rate-papers` | 1-5 星标签、评级依据 | 想按当前研究主题给文献分优先级 |
| `adam-zotero-fulltext-summary` | Zotero 子笔记 `全文总结` | 想批量生成中文全文总结并放回 Zotero |

建议先用 1-3 篇论文做测试，再放大到整个集合或整个文献库。

## 2. 安装 Zotero 9

1. 到 Zotero 官网下载并安装 Zotero Desktop。
2. 打开 Zotero，确认版本为 Zotero 9 或更新版本。
3. 保持 Zotero 运行。Codex 读取和写入 Zotero 时通常需要 Zotero Desktop 开着。

Zotero 9 的发布和更新记录可参考官方 [Zotero changelog](https://www.zotero.org/support/changelog)。

## 3. 打开 Zotero 本地通信

Zotero 9 的本地 API 在 `localhost:23119/api/` 下提供本地数据库访问。设置步骤：

1. 打开 Zotero。
2. 进入 `Settings/Preferences -> Advanced`。
3. 勾选 `Allow other applications on this computer to communicate with Zotero`。
4. 重启 Zotero。

如果 Codex 连接不上，可以检查高级配置：

1. 在 Zotero 里打开 Config Editor。
2. 搜索 `extensions.zotero.httpServer.enabled`，确保为 `true`。
3. 搜索 `extensions.zotero.httpServer.port`，确保为 `23119`。

PowerShell 快速检查端口：

```powershell
Test-NetConnection 127.0.0.1 -Port 23119
```

如果 `TcpTestSucceeded` 是 `True`，说明 Zotero 本地端口已经打开。端口打开不代表写入桥接也可用，写入桥接需要下一节的 JS bridge 或 cli-bridge。

## 4. 安装 Zotero 插件和本地桥接

### 4.1 Zotero 插件安装通用方法

大多数 Zotero 插件会发布 `.xpi` 文件：

1. 从插件项目的 Release 页面下载 `.xpi`。
2. 在 Zotero 中打开 `Tools -> Plugins`。
3. 点击右上角齿轮。
4. 选择 `Install Plugin From File...`。
5. 选择下载好的 `.xpi` 文件。
6. 按提示重启 Zotero。

如果用 Firefox 下载 `.xpi`，建议右键链接并选择保存文件，避免浏览器误以为这是 Firefox 扩展。

### 4.2 写入 Zotero 需要 JS bridge / cli-bridge

Zotero 官方本地 API 很适合读取条目、标签、附件和全文索引。本项目中的写入类任务，例如添加星级标签、创建 `全文总结` 笔记、导入 PDF 附件，则需要一个能在 Zotero 本地执行受控 JavaScript 的桥接能力。

本项目的 workflow 默认把写入端点称为：

```text
http://127.0.0.1:23119/cli-bridge/eval
```

你可以使用已有的本地 Zotero JS bridge / cli-bridge 插件，也可以根据自己的环境替换成等价工具。关键要求是：

- 写操作发生在本机 Zotero Desktop 内。
- 不需要把 Zotero 数据库或凭据上传到云端。
- 能按 Zotero item key 找到父条目。
- 能执行添加标签、创建子笔记、导入附件等 Zotero 原生操作。
- 每次写入后能重新读取 Zotero 子项进行验证。

如果你的桥接端点不是 `cli-bridge/eval`，在让 Codex 执行任务前说明端点名称和调用方式。

### 4.3 pdf2zh 翻译插件

如果要运行 `adam-zotero-pdf2zh-translate`，需要安装并配置 [zotero-pdf2zh](https://github.com/guaguastandup/zotero-pdf2zh) 或等价的 pdf2zh/BabelDOC 服务。

典型准备包括：

1. 安装 Zotero 侧 pdf2zh `.xpi` 插件。
2. 安装并启动本机 pdf2zh server。
3. 配置翻译服务和 API key。
4. 先手动翻译 1 篇论文，确认 Zotero 中能生成或导入双语 PDF。
5. 确认日志里不会打印 API key。

本项目默认把双语 PDF 当作阅读成果，而不是总结来源。生成 `全文总结` 时仍然优先读取英文原文 PDF。

### 4.4 Better BibTeX 可选

如果你需要稳定 citation key、BibTeX 导出、LaTeX/Markdown 写作联动，可以安装 [Better BibTeX](https://retorque.re/zotero-better-bibtex/installation/)。

这个插件不是本项目必需项。没有 Better BibTeX 时，Zotero item key 仍然可以作为本项目内部 workflow 的稳定标识。

## 5. 安装 Codex skills

打开 PowerShell：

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

检查：

```powershell
Get-ChildItem "$HOME\.codex\skills" -Directory | Where-Object Name -like "adam-zotero-*"
```

然后重启 Codex，或新开一个 Codex 线程。

## 6. 第一次测试建议

不要一上来处理整个文献库。推荐这样测试：

1. 在 Zotero 中创建一个测试集合，例如 `adam-zotero-test`。
2. 放入 1-3 篇你熟悉的论文。
3. 至少保证其中 1 篇有英文原文 PDF。
4. 如果测试翻译，先手动确认 pdf2zh server 能翻译 1 篇。
5. 如果测试写入，先确认 JS bridge / cli-bridge 可用。

可以先让 Codex 只读不写：

```text
使用 $adam-zotero-rate-papers，扫描 Zotero 集合 adam-zotero-test，生成评级 inventory 和建议评级报告，不要写入标签。
```

确认报告无误后，再允许写入：

```text
继续上一步，对 adam-zotero-test 中的条目写入星级标签。每个条目写入后重新读取 Zotero 验证。
```

测试全文总结：

```text
使用 $adam-zotero-fulltext-summary，只处理 adam-zotero-test 中第一篇有英文原文 PDF 且没有“全文总结”的论文。生成中文全文总结，审查通过后写入 Zotero 子笔记。
```

## 7. 常用任务提示词

### 7.1 补全文 PDF

```text
使用 $adam-zotero-match-attach-pdfs，把 D:\Downloads\ZoteroPaperDownload 里的 PDF 匹配到 Zotero 集合“第一篇小论文”中缺少英文原文 PDF 的条目。
只自动导入高置信匹配。DOI 冲突、标题不一致、多候选的情况写入 needs-review，不要猜。
```

### 7.2 运行 pdf2zh 双语翻译

```text
使用 $adam-zotero-pdf2zh-translate，处理 Zotero 集合“第一篇小论文”中有 Full Text PDF 但没有 PDF2zh 双语对照附件的条目。
串行执行。每篇翻译完成后导回原条目，并校验文件存在、页数、SHA256 和 Zotero 附件可读性。
```

### 7.3 给论文打星级

```text
使用 $adam-zotero-rate-papers，按我的研究主题“无人机自由空间光通信、PAT、姿态扰动建模、链路稳定性”给 Zotero 集合“第一篇小论文”的论文打 1-5 星。
先读取标题、摘要、关键词、已有标签、PDF 摘要和结论，再给评级。不要只根据标题判断。
每条评级都写一句依据，并生成 JSONL 审计记录。
```

### 7.4 生成全文总结

```text
使用 $adam-zotero-fulltext-summary，处理 Zotero 文献库中所有 5 星、有英文原文 PDF、且没有“全文总结”的论文。
每次只处理一篇。只读取英文原文 PDF，不读取 PDF2zh 或双语 PDF。
总结必须是中文，尽量中文化，避免不必要的中英文混杂。
每篇生成后由审查智能体检查准确性、模板完整性、关键数据、中文化表达和是否有幻觉，通过后再写入 Zotero。
```

### 7.5 处理完 5 星后继续 4 星

```text
重新检查所有 5 星论文。如果有英文原文 PDF 且没有“全文总结”，继续补写。
如果 5 星都完成，再开始处理 4 星论文。仍然一篇一篇顺序执行，并保留审查记录。
```

## 8. 报告和日志建议

建议每次运行都创建一个时间戳目录，例如：

```text
D:\zotero-pdf2zh\batch-runs\summary-2026-06-30-1530\
```

常见文件：

- `precheck.json`：Zotero、桥接、目录、插件状态。
- `inventory.jsonl`：候选条目和附件清单。
- `queue.json`：实际待处理队列。
- `progress.jsonl`：每篇处理结果。
- `review-log.jsonl`：审查意见和通过状态。
- `skipped.jsonl`：跳过原因。
- `final-report.md`：给人看的最终报告。

这些记录用于断点续跑，也用于排查写错条目、读错 PDF、重复生成笔记等问题。

## 9. 全文总结质量标准

每篇 `全文总结` 写入前应检查：

- 是否只读取英文原文 PDF。
- 是否错误读取了 PDF2zh、双语对照或 `.compare.pdf`。
- 研究背景、目的意义、可行性分析、研究方法、研究结论、创新点、技术亮点是否完整。
- 实验、仿真、理论推导、综述论文是否区分清楚。
- 关键数字、单位、实验条件是否来自论文。
- 中文是否自然，能翻译成中文的术语尽量中文化。
- 是否避免了没必要的中英文混杂。
- 是否把论文自己的结论和智能体评价分开。
- 是否适合作为 Zotero 中长期笔记保存。

## 10. 常见问题

### Zotero 端口 23119 不通

- 确认 Zotero 正在运行。
- 确认打开了 `Allow other applications on this computer to communicate with Zotero`。
- 检查防火墙或安全软件。
- 重启 Zotero 后再试。

### local API 能读，但不能写

这是正常的。官方 local API 主要用于本地数据访问。写入星级、笔记、附件通常需要 JS bridge / cli-bridge 或等价的 Zotero 写入工具。

### Codex 找不到 skill

- 确认 skill 文件夹已经复制到 `$HOME\.codex\skills`。
- 确认每个 skill 文件夹下都有 `SKILL.md`。
- 重启 Codex 或新开线程。

### 总结里中英文混杂太多

在提示词里明确要求：

```text
总结需要中文化，除通用缩写和论文术语首次出现外，尽量不要中英文混杂。审查时把这一项作为硬性检查。
```

`adam-zotero-fulltext-summary` 已经把“中文化表达”列为审查项。

### 已经有“全文总结”怎么办

默认跳过，避免覆盖人工修改过的笔记。如果确实要重写，需要明确说“允许更新已有全文总结”。

### 双语 PDF 能不能作为总结来源

默认不能。双语 PDF 可能包含机器翻译错误、乱码或排版污染。总结应读取英文原文 PDF。只有在没有原文 PDF 且你明确允许时，才考虑用双语 PDF。

## 11. 推荐共享方式

如果把项目分享给别人，建议同时说明：

- 这是 Codex skills，不是 Zotero 插件。
- 必须先安装 Zotero Desktop 并打开本地通信。
- 写入 Zotero 需要本地 JS bridge / cli-bridge。
- pdf2zh 翻译需要单独安装和配置 zotero-pdf2zh。
- 批量写入前务必先用小集合测试。
- 不要把 API key、Zotero 凭据、翻译服务 token 写入日志或提交到 GitHub。

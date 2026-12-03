# My Skill Hub

[English](README_en.md)

我个人制作并持续维护的开源 Agent Skills 合集，涵盖 **macOS 远程控制与桌面自动化**、**组会汇报与中文排版**、**碎片记录** 以及 **本地数据看板与算力工具**。

各 skill 的源码、依赖、文档与发布包均由对应公开仓库独立维护，本仓库负责分类整理与总索引。

## 速览

| 分类 | Skill | 一句话说明 | 适用环境 | 快捷入口 |
| --- | --- | --- | --- | --- |
| 桌面与远程控制 | [Mac Remote Control via OpenCode](https://github.com/caseclose/mac-remote-control-via-opencode) | 手机端远程 OpenCode 借助 `AXUIElement` 与 Computer Use 读写并操控 macOS 应用 | OpenCode · macOS | [README](https://github.com/caseclose/mac-remote-control-via-opencode#readme) · [SKILL.md](https://github.com/caseclose/mac-remote-control-via-opencode/blob/main/SKILL.md) |
| 桌面与远程控制 | [Mac Remote Control via WB](https://github.com/caseclose/mac-remote-control-via-wb) | 手机端 WorkBuddy 远程读写任意窗口型桌面应用：本地快速读屏、终端缓冲区、自适应等待 | WorkBuddy · macOS | [README](https://github.com/caseclose/mac-remote-control-via-wb#readme) · [SKILL.md](https://github.com/caseclose/mac-remote-control-via-wb/blob/main/skills/mac-remote-control-via-wb/SKILL.md) |
| 桌面与远程控制 | [Computer Use Skill](https://github.com/caseclose/computer-use-skill) | 独立 Chromium 会话操作网页 + macOS 辅助功能控制原生应用 | Codex · WorkBuddy · Node.js 20+ | [README](https://github.com/caseclose/computer-use-skill#readme) · [Releases](https://github.com/caseclose/computer-use-skill/releases) |
| 汇报与记录 | [Explain Your Work](https://github.com/caseclose/explain-your-work) | 用 `eyw` 把实验日志与评测整理为一页组会底稿并模拟同事追问 | Codex · Claude Code · 通用聊天 | [在线体验](https://caseclose.github.io/explain-your-work/zh.html) · [README](https://github.com/caseclose/explain-your-work/blob/main/README.zh-CN.md#快速开始) |
| 汇报与记录 | [Human Format](https://github.com/caseclose/human-format) | 中文周报与技术汇报去 AI 味、术语降维与排版校验（附 `check_spacing.py`） | Cursor · Claude Code · Codex | [在线检测](https://caseclose.github.io/human-format/) · [README](https://github.com/caseclose/human-format#readme) |
| 汇报与记录 | [Brain Dump](https://github.com/caseclose/brain-dump-skill) | 随口把零散想法、待办与进展记入 `BRAINDUMP.md`，不填表、不追问 | 通用 Agent（零依赖） | [README](https://github.com/caseclose/brain-dump-skill#readme) · [SKILL.md](https://github.com/caseclose/brain-dump-skill/blob/main/SKILL.md) |
| 看板与算力工具 | [HTML Viewer](https://github.com/caseclose/html-viewer-skill) | 将本地表格、JSONL、日志与图片生成为网页看板并通过 HTTP 服务查看 | Claude Code · Python 3.8+ | [README](https://github.com/caseclose/html-viewer-skill#readme) · [SKILL.md](https://github.com/caseclose/html-viewer-skill/blob/main/SKILL.md) |
| 看板与算力工具 | [GPU Occupy](https://github.com/caseclose/gpu_utl_occupy_skill) | 支持 CUDA / MLU / NPU 的可控算力负载调节与多机网页状态看板 | Linux · Python 3 · PyTorch | [README](https://github.com/caseclose/gpu_utl_occupy_skill#readme) · [SKILL.md](https://github.com/caseclose/gpu_utl_occupy_skill/blob/main/SKILL.md) |

---

## 桌面与远程控制

### 📱 Mac Remote Control（手机远程控制 Mac 桌面应用）

两个技能均用于「人在外面通过手机端向家里/工位 Mac 发指令，查看或操作 Cursor（Grok Build）、ChatGPT 等桌面应用」，按使用的远程宿主客户端二选一即可：

- **OpenCode 通道** → [Mac Remote Control via OpenCode](https://github.com/caseclose/mac-remote-control-via-opencode)：优先通过 `AXUIElement` 辅助功能直接无损读取文本与状态，搭配 `screencapture` + Apple Vision OCR + `CGEvent` 键鼠控制，自带 `mac_cu.py`。
- **WorkBuddy 通道** → [Mac Remote Control via WB](https://github.com/caseclose/mac-remote-control-via-wb)：基于 `workbuddy-computer-use` 编排窗口发现、指令投递与文字回传协议，内置本地窗口解析 + 单窗口截图 + 像素差轮询脚本 `watch_window.py` 与终端缓冲区脚本 `terminal_buffer.sh`，只读路径约 0.45 秒。

#### 1. [Mac Remote Control via OpenCode](https://github.com/caseclose/mac-remote-control-via-opencode)

通过手机端等远程 OpenCode 会话控制本机 macOS 桌面应用，结合 `AXUIElement` 辅助功能与 Computer Use（`screencapture` + Apple Vision OCR + `CGEvent` 键鼠控制），支持读取 Cursor（Grok Build）、ChatGPT、WorkBuddy、Chrome、微信、飞书等软件的实时最新输出，并将远程指令输入到目标软件输入框并执行。

- **用法示例：** `帮我看下 Grok Build 现在最新输出是什么。` 或 `在 ChatGPT 里输入并执行：检查一下下一步计划。`
- **适用环境：** OpenCode 等支持 `SKILL.md` 的 Agent；macOS 系统自带 Python 3 与 PyObjC，需要辅助功能授权（截图与 OCR 需屏幕录制授权）。
- **入口：** [原仓库与安装说明](https://github.com/caseclose/mac-remote-control-via-opencode#readme) · [SKILL.md](https://github.com/caseclose/mac-remote-control-via-opencode/blob/main/SKILL.md) · [mac_cu.py](https://github.com/caseclose/mac-remote-control-via-opencode/blob/main/scripts/mac_cu.py)

#### 2. [Mac Remote Control via WB](https://github.com/caseclose/mac-remote-control-via-wb)

手机端 WorkBuddy 远程会话下发指令后，在本机读取或操作几乎任何带窗口的桌面应用——AI 客户端（Cursor / Grok Build、ChatGPT）、浏览器、终端、编辑器、Finder、邮件、IM——把最新输出以手机一屏读完的纯文字回传，或把指令原样输入并执行。按类型自动选择读取通道，纯本机读取约 0.45 秒，终端还能直接读滚动缓冲区全文。

- **用法示例：** `看 grok`、`等 chatgpt`、`发 cursor：重构这个函数并补单测`、`终端：git status`、`列窗口`。
- **适用环境：** WorkBuddy（需 `workbuddy-computer-use` 插件与辅助功能、屏幕录制授权）、macOS、系统 Python 3；无强制第三方依赖（像素差优先 Pillow，缺失回退 Quartz）。
- **入口：** [原仓库与安装说明](https://github.com/caseclose/mac-remote-control-via-wb#readme) · [SKILL.md](https://github.com/caseclose/mac-remote-control-via-wb/blob/main/skills/mac-remote-control-via-wb/SKILL.md) · [watch_window.py](https://github.com/caseclose/mac-remote-control-via-wb/blob/main/skills/mac-remote-control-via-wb/scripts/watch_window.py) · [app_adapters.md](https://github.com/caseclose/mac-remote-control-via-wb/blob/main/skills/mac-remote-control-via-wb/references/app_adapters.md)

### 🖥️ [Computer Use Skill](https://github.com/caseclose/computer-use-skill)

通过持续运行的 JavaScript 会话操作独立 Chromium（或本机 Chrome），并通过 macOS 辅助功能接口读取和操作原生应用。适合网页信息读取、表单填写、截图与多步骤界面任务。

- **用法示例：** `使用 computer-use-skill，用本机 Chrome 打开 example.com，告诉我页面标题和一级标题。`
- **适用环境：** Codex、WorkBuddy 等支持终端执行的 Agent；Node.js 20+。原生应用操作需要 macOS 与辅助功能授权。
- **入口：** [原仓库与安装说明](https://github.com/caseclose/computer-use-skill#readme) · [SKILL.md](https://github.com/caseclose/computer-use-skill/blob/main/skills/computer-use-skill/SKILL.md) · [Releases / WorkBuddy 技能包](https://github.com/caseclose/computer-use-skill/releases)

---

## 汇报与记录

### 🗂️ [Explain Your Work](https://github.com/caseclose/explain-your-work)

把实验日志、评测代码和具体案例整理成一页组会底稿，每个关键数字都附上出处。开会前可以让 Agent 扮演同事，一次追问一题，比如“导出了多少样本，训练实际读了多少？”

- **用法示例：** `eyw，给这次实验出一页组会底稿。` 或 `eyw，扮演同事追问我。`
- **适用环境：** Codex、Claude Code 等支持 Agent Skills 的客户端；普通聊天也可使用[独立提示词](https://github.com/caseclose/explain-your-work/blob/main/PROMPT.md)。
- **入口：** [在线体验组会追问](https://caseclose.github.io/explain-your-work/zh.html) · [中文安装说明](https://github.com/caseclose/explain-your-work/blob/main/README.zh-CN.md#快速开始) · [SKILL.md](https://github.com/caseclose/explain-your-work/blob/main/skills/explain-your-work/SKILL.md)

### ✍️ [Human Format](https://github.com/caseclose/human-format)

面向中文周报、月报与技术汇报的去 AI 味与重构技能：清除汉字与英文数字间的多余空格、`**小标题**：` 套娃和空话，把内部类名与生僻简称翻译为通用工程表达，按需探活并挂载在线看板链接；配套零依赖校验脚本 `scripts/check_spacing.py`。

- **用法示例：** `用 human-format 润色这段周报。` 或 `python3 scripts/check_spacing.py --fix report.md`
- **适用环境：** Cursor、Claude Code、Codex 等支持 `SKILL.md` 的客户端；命令行校验脚本仅依赖 Python 标准库。
- **入口：** [在线检测与试用](https://caseclose.github.io/human-format/) · [原仓库与安装说明](https://github.com/caseclose/human-format#readme) · [SKILL.md](https://github.com/caseclose/human-format/blob/main/SKILL.md)

### 📝 [Brain Dump](https://github.com/caseclose/brain-dump-skill)

> 随口说，简短记。

把零散想法、待办和进展增量整理到工作区的 `BRAINDUMP.md`。不填表、不追问；每轮只改相关条目，简短回复变化，说「全貌 / 完整版」再展示完整记录。

- **用法示例：** `记一下，推理加速先测 A 模型，季度汇报下周准备，还有报销。` 或 `报销交完了。`
- **适用环境：** 支持 `SKILL.md` 的任意 Agent 客户端；纯指令技能，无脚本、无外部依赖。
- **入口：** [原仓库与安装说明](https://github.com/caseclose/brain-dump-skill#readme) · [SKILL.md](https://github.com/caseclose/brain-dump-skill/blob/main/SKILL.md) · [examples.md](https://github.com/caseclose/brain-dump-skill/blob/main/examples.md)

---

## 看板与算力工具

### 📊 [HTML Viewer](https://github.com/caseclose/html-viewer-skill)

把本地表格（CSV/TSV）、JSON/JSONL、日志、Markdown、图片和评测结果生成为单文件自包含网页或看板，通过本机 HTTP 服务查看，支持局域网访问。

- **用法示例：** `python3 scripts/quick_view.py results.csv` 或在对话中让 Agent 将本地评测结果做成交互式看板。
- **适用环境：** Claude Code 等支持 `SKILL.md` 和 Python 脚本执行的 Agent；Python 3.8+，仅使用标准库。
- **入口：** [原仓库与安装说明](https://github.com/caseclose/html-viewer-skill#readme) · [SKILL.md](https://github.com/caseclose/html-viewer-skill/blob/main/SKILL.md)
- **使用提示：** 服务默认监听 `0.0.0.0` 且无鉴权；可使用 `--local-only` 限制为本机访问，或使用 `--require-key` 添加访问密钥。

### ⚡ [GPU Occupy](https://github.com/caseclose/gpu_utl_occupy_skill)

在指定的 **NVIDIA GPU（CUDA）**、**寒武纪 MLU** 或 **华为昇腾 NPU** 上运行可控矩阵计算负载，支持目标平均利用率、多卡、后台运行与状态查询；配套加速卡网页看板，可监控本地与多台 SSH 节点设备并远程启停占卡。

- **用法示例：** `用 gpu-occupy 查看这台节点上 CUDA 卡的状态。` 或 `./occupy_gpu 0,1 --pct 80`
- **适用环境：** Codex、Claude Code、Cursor、OpenCode、CodeBuddy 等支持 Agent Skills 的客户端，也可独立命令行运行；需要 Python 3 与对应后端的 PyTorch / 驱动环境。
- **入口：** [原仓库与使用说明](https://github.com/caseclose/gpu_utl_occupy_skill#readme) · [SKILL.md](https://github.com/caseclose/gpu_utl_occupy_skill/blob/main/SKILL.md) · [网页看板说明](https://github.com/caseclose/gpu_utl_occupy_skill/blob/main/references/dashboard.md)

---

## 如何使用

1. 在上方按任务挑选需要的 skill，进入对应公开仓库。
2. 按照原仓库 README 安装到你的 Agent 技能目录（常见路径如 `~/.agents/skills/`、`~/.claude/skills/`、`~/.cursor/skills/`、`~/.workbuddy/skills/`，部分仓库支持 `npx skills add`），并配置所需权限或运行环境。
3. 后续更新、Release 技能包下载与问题反馈，请直接在各 skill 原仓库进行。

## 关于这个 Hub

本仓库统一收录并索引我发布的开源 Agent Skills，具体实现、脚本、文档与版本发布均在各自仓库维护。新增或更新 skill 时，同步维护本页的速览表与分类条目即可。

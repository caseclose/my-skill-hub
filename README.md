# My Skill Hub

[English](README_en.md)

我个人制作的开源 Agent Skills 合集，涵盖浏览器与 macOS 自动化、本地数据看板、GPU 工具、组会汇报准备与中文汇报排版。

选择需要的 skill，前往对应公开仓库查看说明、下载和安装。各 skill 的代码、依赖、版本和发布包均由原仓库维护。

## Skills

### 🗂️ [Explain Your Work](https://github.com/caseclose/explain-your-work)

把实验日志、评测代码和具体案例整理成一页组会底稿，每个关键数字都附上出处。开会前可以让 Agent 扮演同事，一次追问一题，比如“导出了多少样本，训练实际读了多少？”

- **用法示例**　`eyw，给这次实验出一页组会底稿。` 或 `eyw，扮演同事追问我。`
- **适用环境**　Codex、Claude Code 等支持 Agent Skills 的客户端。普通聊天也可使用[独立提示词](https://github.com/caseclose/explain-your-work/blob/main/PROMPT.md)。
- **入口**　[在线体验组会追问](https://caseclose.github.io/explain-your-work/zh.html) · [中文安装说明](https://github.com/caseclose/explain-your-work/blob/main/README.zh-CN.md#快速开始) · [SKILL.md](https://github.com/caseclose/explain-your-work/blob/main/skills/explain-your-work/SKILL.md)

### ✍️ [Human Format](https://github.com/caseclose/human-format)

面向中文周报、月报与技术汇报的去AI味与重构技能：清除汉字与英文数字间的多余空格、`**小标题**：`套娃和空话，把内部类名与生僻简称翻译为通用工程表达，按需探活并挂载在线看板链接；配套零依赖校验脚本`scripts/check_spacing.py`。

- **用法示例**　`用 human-format 润色这段周报。` 或 `python3 scripts/check_spacing.py --fix report.md`
- **适用环境**　Cursor、Claude Code、Codex 等支持 `SKILL.md` 的客户端；脚本仅依赖 Python 标准库。
- **入口**　[在线检测与试用](https://caseclose.github.io/human-format/) · [原仓库与安装说明](https://github.com/caseclose/human-format#readme) · [SKILL.md](https://github.com/caseclose/human-format/blob/main/SKILL.md)

### 🖥️ [Computer Use Skill](https://github.com/caseclose/computer-use-skill)

通过独立 Chromium 会话操作网页，通过 macOS 辅助功能接口读取和操作原生应用。适合网页信息读取、表单填写、截图和多步骤界面操作。

- **适用环境：** Codex、WorkBuddy 等支持终端执行的 Agent；Node.js 20+。原生应用操作需要 macOS 与辅助功能授权。
- **入口：** [原仓库与安装说明](https://github.com/caseclose/computer-use-skill#readme) · [SKILL.md](https://github.com/caseclose/computer-use-skill/blob/main/skills/computer-use-skill/SKILL.md) · [Releases / WorkBuddy 技能包](https://github.com/caseclose/computer-use-skill/releases)

### 📱 [Mac Remote Control via OpenCode](https://github.com/caseclose/mac-remote-control-via-opencode)

通过手机端等远程 OpenCode 通道控制本机 macOS 桌面应用，结合 `AXUIElement` 辅助功能与 Computer Use（`screencapture` + Apple Vision OCR + `CGEvent` 键鼠控制），支持读取 Cursor（Grok Build）、ChatGPT、WorkBuddy、Chrome、微信、飞书等软件的实时最新输出，并将远程指令输入到目标软件输入框并执行。

- **用法示例**　`帮我看下 Grok Build 现在最新输出是什么。` 或 `在 ChatGPT 里输入并执行：检查一下下一步计划。`
- **适用环境**　OpenCode 等支持 `SKILL.md` 的 Agent；macOS 系统自带 Python 3 与 PyObjC，需要辅助功能授权（截图与 OCR 需屏幕录制授权）。
- **入口**　[原仓库与安装说明](https://github.com/caseclose/mac-remote-control-via-opencode#readme) · [SKILL.md](https://github.com/caseclose/mac-remote-control-via-opencode/blob/main/SKILL.md) · [mac_cu.py](https://github.com/caseclose/mac-remote-control-via-opencode/blob/main/scripts/mac_cu.py)

### 📊 [HTML Viewer](https://github.com/caseclose/html-viewer-skill)

把本地表格、JSON/JSONL、日志、图片和评测结果生成为网页或看板，通过本机 HTTP 服务查看，支持局域网访问。

- **适用环境：** Claude Code 等支持 `SKILL.md` 和 Python 脚本执行的 Agent；Python 3.8+，仅使用标准库。
- **入口：** [原仓库与安装说明](https://github.com/caseclose/html-viewer-skill#readme) · [SKILL.md](https://github.com/caseclose/html-viewer-skill/blob/main/SKILL.md)
- **使用提示：** 服务默认可被局域网访问且无鉴权；可使用 `--local-only` 限制为本机访问，或使用 `--require-key` 添加访问密钥。

### ⚡ [GPU Occupy](https://github.com/caseclose/gpu_utl_occupy_skill)

在指定 NVIDIA GPU 上运行可控负载，支持多卡、目标平均利用率、后台运行与状态查询。

- **适用环境：** Claude / CodeBuddy 等支持脚本执行的 Agent，也可作为独立命令行工具；需要 Python 3、CUDA 版 PyTorch 与 NVIDIA GPU。
- **入口：** [原仓库与使用说明](https://github.com/caseclose/gpu_utl_occupy_skill#readme) · [SKILL.md](https://github.com/caseclose/gpu_utl_occupy_skill/blob/main/SKILL.md)

### 📱 [Mac Remote Control via WB](https://github.com/caseclose/mac-remote-control-via-wb)

手机端 WorkBuddy 远程会话下发指令后，在本机读取 Cursor / Grok Build、ChatGPT 等桌面应用的最新输出并以文字回传，或把指令输入到应用输入框并执行；内置单窗口截图与画面稳定性轮询脚本，等待长任务输出稳定后再回报。

- **用法示例**　`看看 Grok Build 现在最新的输出，把最后一段发我。` 或 `把「重构这个函数并补单测」发给 Cursor 执行，跑完把结果给我。`
- **适用环境**　WorkBuddy（需 computer-use 插件与辅助功能、屏幕录制授权）、macOS、Python 3 + Pillow。
- **入口**　[原仓库与安装说明](https://github.com/caseclose/mac-remote-control-via-wb#readme) · [SKILL.md](https://github.com/caseclose/mac-remote-control-via-wb/blob/main/skills/mac-remote-control-via-wb/SKILL.md)

## 如何使用

1. 按任务选择上面的 skill，打开它的原仓库。
2. 阅读原仓库 README，按所用 Agent 的方式安装，并配置所需依赖。
3. 查看原仓库的更新、发布版本与 Issues；下载和反馈也直接在原仓库进行。

## 关于这个 Hub

本仓库收录各 skill 的介绍和原仓库入口，具体实现与发布版本在各自的公开仓库维护。新增 skill 时，在此添加简介和公开仓库入口即可。

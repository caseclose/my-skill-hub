# My Skill Hub

[简体中文](README.md)

A collection of open-source agent skills I created, covering browser and macOS automation, local data dashboards, GPU utilities, meeting preparation, and Chinese technical report formatting.

Choose a skill and visit its public repository for documentation, downloads, and installation. Each source repository maintains its own code, dependencies, versions, and release packages.

## Skills

### 🗂️ [Explain Your Work](https://github.com/caseclose/explain-your-work)

Turn run logs, scoring code, and examples into a one-page meeting brief with a source for each key number. Rehearse one follow-up at a time, starting with questions like “How many examples did we export, and how many did the trainer actually read?”

- **Try it** `eyw, make a one-page brief for this run.` or `eyw, quiz me on this run.`
- **Environment** Codex, Claude Code, and other Agent Skills clients. For a regular chat, use the [standalone prompt](https://github.com/caseclose/explain-your-work/blob/main/PROMPT.md).
- **Links** [Try a rehearsal question](https://caseclose.github.io/explain-your-work/) · [Installation guide](https://github.com/caseclose/explain-your-work#quick-start) · [SKILL.md](https://github.com/caseclose/explain-your-work/blob/main/skills/explain-your-work/SKILL.md)

### ✍️ [Human Format](https://github.com/caseclose/human-format)

Polish and restructure Chinese weekly reports, monthly syncs, and technical updates: removes Han-ASCII spacing, bold-prefix list templates, and empty filler, translates obscure internal jargon into clear engineering language, and verifies/attaches live dashboard links. Includes a zero-dependency `scripts/check_spacing.py` checker and fixer.

- **Try it** `Polish this weekly report with human-format.` or `python3 scripts/check_spacing.py --fix report.md`
- **Environment** Cursor, Claude Code, Codex, and other `SKILL.md`-compatible clients; Python standard library only for CLI scripts.
- **Links** [Try the live checker](https://caseclose.github.io/human-format/) · [Source & installation](https://github.com/caseclose/human-format#readme) · [SKILL.md](https://github.com/caseclose/human-format/blob/main/SKILL.md)

### 🖥️ [Computer Use Skill](https://github.com/caseclose/computer-use-skill)

Operate webpages in a dedicated Chromium session and inspect or control native macOS apps through Accessibility. Useful for reading pages, filling forms, taking screenshots, and performing multi-step UI tasks.

- **Environment:** Codex, WorkBuddy, and other agents with terminal access; Node.js 20+. Native app control requires macOS and Accessibility permission.
- **Links:** [Source & installation](https://github.com/caseclose/computer-use-skill#readme) · [SKILL.md](https://github.com/caseclose/computer-use-skill/blob/main/skills/computer-use-skill/SKILL.md) · [Releases / WorkBuddy package](https://github.com/caseclose/computer-use-skill/releases)

### 📱 [Mac Remote Control via OpenCode](https://github.com/caseclose/mac-remote-control-via-opencode)

Remote-control macOS desktop applications from mobile or remote OpenCode sessions via `AXUIElement` Accessibility and Computer Use (`screencapture` + Apple Vision OCR + `CGEvent`). Reads live output and status from Cursor (Grok Build), ChatGPT, WorkBuddy, Chrome, WeChat, Feishu, and more, and pastes/submits prompts directly into target app composers.

- **Try it** `Check the latest output in Grok Build.` or `Send this prompt to ChatGPT and run it: ...`
- **Environment** OpenCode and other `SKILL.md`-compatible agents on macOS; uses built-in Python 3 + PyObjC with Accessibility permission (plus Screen Recording for screenshots/OCR).
- **Links** [Source & installation](https://github.com/caseclose/mac-remote-control-via-opencode#readme) · [SKILL.md](https://github.com/caseclose/mac-remote-control-via-opencode/blob/main/SKILL.md) · [mac_cu.py](https://github.com/caseclose/mac-remote-control-via-opencode/blob/main/scripts/mac_cu.py)

### 📊 [HTML Viewer](https://github.com/caseclose/html-viewer-skill)

Turn local tables, JSON/JSONL, logs, images, and evaluation results into web pages or dashboards, served over a local HTTP server with optional LAN access.

- **Environment:** Claude Code and other agents that support `SKILL.md` and Python scripts; Python 3.8+, standard library only.
- **Links:** [Source & installation](https://github.com/caseclose/html-viewer-skill#readme) · [SKILL.md](https://github.com/caseclose/html-viewer-skill/blob/main/SKILL.md)
- **Usage note:** The server is LAN-accessible without authentication by default. Use `--local-only` for loopback access or `--require-key` for an access key.

### ⚡ [GPU Occupy](https://github.com/caseclose/gpu_utl_occupy_skill)

Run a controlled workload on selected NVIDIA GPUs, with multi-GPU support, target average utilization, background execution, and status queries.

- **Environment:** Claude / CodeBuddy and other agents with script execution, or standalone CLI use; Python 3, CUDA-enabled PyTorch, and NVIDIA GPUs.
- **Links:** [Source & usage](https://github.com/caseclose/gpu_utl_occupy_skill#readme) · [SKILL.md](https://github.com/caseclose/gpu_utl_occupy_skill/blob/main/SKILL.md)

### 📱 [Mac Remote Control via WB](https://github.com/caseclose/mac-remote-control-via-wb)

Drive macOS desktop apps from a phone through a WorkBuddy remote session: read the latest output from Cursor / Grok Build, ChatGPT and similar apps as plain text, send instructions into their input boxes, and wait for streaming responses to settle before reporting back. Includes a single-window screenshot helper and a pixel-diff stability loop.

- **Try it** `Show me the latest Grok Build output.` or `Send "refactor this and add tests" to Cursor and report the result.`
- **Environment** WorkBuddy with the computer-use plugin (Accessibility + Screen Recording), macOS, Python 3 + Pillow.
- **Links** [Source & installation](https://github.com/caseclose/mac-remote-control-via-wb#readme) · [SKILL.md](https://github.com/caseclose/mac-remote-control-via-wb/blob/main/skills/mac-remote-control-via-wb/SKILL.md)

## Getting started

1. Choose a skill above and open its source repository.
2. Follow that repository's README to install it for your agent and set up dependencies.
3. Use the source repository for updates, releases, downloads, and issue reports.

## About this hub

This repository collects skill descriptions and source repository links. Implementations and releases are maintained in each skill's public repository. To add a skill, add its description and public repository link here.

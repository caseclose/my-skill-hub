# My Skill Hub

[简体中文](README.md)

A curated index of open-source agent skills I created and maintain, covering **macOS remote control & desktop automation**, **meeting briefs & Chinese report polishing**, **zero-friction worklog capture**, and **local data dashboards & accelerator utilities**.

Each skill maintains its own code, dependencies, releases, and detailed documentation in its public repository.

## Overview

| Category | Skill | Summary | Environment | Links |
| --- | --- | --- | --- | --- |
| Desktop & Remote Control | [Mac Remote Control via OpenCode](https://github.com/caseclose/mac-remote-control-via-opencode) | Drive macOS desktop apps from mobile OpenCode via `AXUIElement` & Computer Use | OpenCode · macOS | [README](https://github.com/caseclose/mac-remote-control-via-opencode#readme) · [SKILL.md](https://github.com/caseclose/mac-remote-control-via-opencode/blob/main/SKILL.md) |
| Desktop & Remote Control | [Mac Remote Control via WB](https://github.com/caseclose/mac-remote-control-via-wb) | Drive any windowed macOS app from mobile WorkBuddy: fast local reads, terminal scrollback, adaptive waiting | WorkBuddy · macOS | [README](https://github.com/caseclose/mac-remote-control-via-wb#readme) · [SKILL.md](https://github.com/caseclose/mac-remote-control-via-wb/blob/main/skills/mac-remote-control-via-wb/SKILL.md) |
| Desktop & Remote Control | [Computer Use Skill](https://github.com/caseclose/computer-use-skill) | Persistent JS session for Chromium/Chrome & macOS Accessibility UI automation | Codex · WorkBuddy · Node.js 20+ | [README](https://github.com/caseclose/computer-use-skill#readme) · [Releases](https://github.com/caseclose/computer-use-skill/releases) |
| Reporting & Notes | [Explain Your Work](https://github.com/caseclose/explain-your-work) | Use `eyw` to turn run logs into a one-page brief and rehearse follow-up questions | Codex · Claude Code · Chat | [Demo](https://caseclose.github.io/explain-your-work/) · [README](https://github.com/caseclose/explain-your-work#quick-start) |
| Reporting & Notes | [Human Format](https://github.com/caseclose/human-format) | Polish Chinese weekly/tech reports (remove AI filler & Han-ASCII spacing) with `check_spacing.py` | Cursor · Claude Code · Codex | [Live Checker](https://caseclose.github.io/human-format/) · [README](https://github.com/caseclose/human-format#readme) |
| Reporting & Notes | [Brain Dump](https://github.com/caseclose/brain-dump-skill) | Zero-friction capture of scattered ideas, plans, and todos into `BRAINDUMP.md` | Any Agent (zero deps) | [README](https://github.com/caseclose/brain-dump-skill#readme) · [SKILL.md](https://github.com/caseclose/brain-dump-skill/blob/main/SKILL.md) |
| Dashboards & Utilities | [HTML Viewer](https://github.com/caseclose/html-viewer-skill) | Turn local CSV/JSONL/logs/images into self-contained web dashboards over HTTP | Claude Code · Python 3.8+ | [README](https://github.com/caseclose/html-viewer-skill#readme) · [SKILL.md](https://github.com/caseclose/html-viewer-skill/blob/main/SKILL.md) |
| Dashboards & Utilities | [GPU Occupy](https://github.com/caseclose/gpu_utl_occupy_skill) | Controlled workloads on CUDA / MLU / NPU with a multi-node SSH monitoring dashboard | Linux · Python 3 · PyTorch | [README](https://github.com/caseclose/gpu_utl_occupy_skill#readme) · [SKILL.md](https://github.com/caseclose/gpu_utl_occupy_skill/blob/main/SKILL.md) |

---

## Desktop & Remote Control

### 📱 Mac Remote Control (Drive Mac Desktop Apps from Mobile)

Both skills let you inspect and operate desktop apps (Cursor / Grok Build, ChatGPT, Chrome, etc.) on a Mac from a phone. Pick the one matching your remote host client:

- **For OpenCode** → [Mac Remote Control via OpenCode](https://github.com/caseclose/mac-remote-control-via-opencode): reads live text/status losslessly via `AXUIElement` Accessibility, paired with `screencapture` + Apple Vision OCR + `CGEvent` and a standalone `mac_cu.py` CLI.
- **For WorkBuddy** → [Mac Remote Control via WB](https://github.com/caseclose/mac-remote-control-via-wb): orchestrates `workbuddy-computer-use` for window discovery, prompt injection, and plain-text reporting, with a local window resolver, single-window pixel-diff watcher `watch_window.py` and terminal scrollback reader `terminal_buffer.sh`; reads take ~0.45 s.

#### 1. [Mac Remote Control via OpenCode](https://github.com/caseclose/mac-remote-control-via-opencode)

Remote-control macOS desktop applications from mobile or remote OpenCode sessions via `AXUIElement` Accessibility and Computer Use (`screencapture` + Apple Vision OCR + `CGEvent`). Reads live output and status from Cursor (Grok Build), ChatGPT, WorkBuddy, Chrome, WeChat, Feishu, and more, and pastes/submits prompts directly into target app composers.

- **Try it:** `Check the latest output in Grok Build.` or `Send this prompt to ChatGPT and run it: ...`
- **Environment:** OpenCode and other `SKILL.md`-compatible agents on macOS; uses built-in Python 3 + PyObjC with Accessibility permission (plus Screen Recording for screenshots/OCR).
- **Links:** [Source & installation](https://github.com/caseclose/mac-remote-control-via-opencode#readme) · [SKILL.md](https://github.com/caseclose/mac-remote-control-via-opencode/blob/main/SKILL.md) · [mac_cu.py](https://github.com/caseclose/mac-remote-control-via-opencode/blob/main/scripts/mac_cu.py)

#### 2. [Mac Remote Control via WB](https://github.com/caseclose/mac-remote-control-via-wb)

Inspect or control almost any macOS app with a visible window from a phone through a WorkBuddy remote session — AI clients (Cursor / Grok Build, ChatGPT), browsers, terminals, editors, Finder, Mail and IM — returning plain-text results that fit one phone screen, or typing instructions into an app and submitting them. Picks a read channel per app type, reads locally in ~0.45 s, and can pull a terminal scrollback buffer in full.

- **Try it:** `check grok`, `wait chatgpt`, `send cursor: refactor this and add tests`, `terminal: git status`, `list windows`.
- **Environment:** WorkBuddy with the `workbuddy-computer-use` plugin (Accessibility + Screen Recording), macOS, system Python 3; no mandatory third-party deps (pixel diffing prefers Pillow, falls back to Quartz).
- **Links:** [Source & installation](https://github.com/caseclose/mac-remote-control-via-wb#readme) · [SKILL.md](https://github.com/caseclose/mac-remote-control-via-wb/blob/main/skills/mac-remote-control-via-wb/SKILL.md) · [watch_window.py](https://github.com/caseclose/mac-remote-control-via-wb/blob/main/skills/mac-remote-control-via-wb/scripts/watch_window.py) · [app_adapters.md](https://github.com/caseclose/mac-remote-control-via-wb/blob/main/skills/mac-remote-control-via-wb/references/app_adapters.md)

### 🖥️ [Computer Use Skill](https://github.com/caseclose/computer-use-skill)

Operate webpages in a dedicated Chromium (or local Chrome) session via a persistent JavaScript runtime, and inspect or control native macOS apps through Accessibility. Useful for reading pages, filling forms, taking screenshots, and performing multi-step UI tasks.

- **Try it:** `Use computer-use-skill to open example.com in Chrome and tell me the page title and H1.`
- **Environment:** Codex, WorkBuddy, and other agents with terminal access; Node.js 20+. Native app control requires macOS and Accessibility permission.
- **Links:** [Source & installation](https://github.com/caseclose/computer-use-skill#readme) · [SKILL.md](https://github.com/caseclose/computer-use-skill/blob/main/skills/computer-use-skill/SKILL.md) · [Releases / WorkBuddy package](https://github.com/caseclose/computer-use-skill/releases)

---

## Reporting & Notes

### 🗂️ [Explain Your Work](https://github.com/caseclose/explain-your-work)

Turn run logs, scoring code, and examples into a one-page meeting brief with a source for each key number. Rehearse one follow-up at a time, starting with questions like “How many examples did we export, and how many did the trainer actually read?”

- **Try it:** `eyw, make a one-page brief for this run.` or `eyw, quiz me on this run.`
- **Environment:** Codex, Claude Code, and other Agent Skills clients. For a regular chat, use the [standalone prompt](https://github.com/caseclose/explain-your-work/blob/main/PROMPT.md).
- **Links:** [Try a rehearsal question](https://caseclose.github.io/explain-your-work/) · [Installation guide](https://github.com/caseclose/explain-your-work#quick-start) · [SKILL.md](https://github.com/caseclose/explain-your-work/blob/main/skills/explain-your-work/SKILL.md)

### ✍️ [Human Format](https://github.com/caseclose/human-format)

Polish and restructure Chinese weekly reports, monthly syncs, and technical updates: removes Han-ASCII spacing, bold-prefix list templates, and empty filler, translates obscure internal jargon into clear engineering language, and verifies/attaches live dashboard links. Includes a zero-dependency `scripts/check_spacing.py` checker and fixer.

- **Try it:** `Polish this weekly report with human-format.` or `python3 scripts/check_spacing.py --fix report.md`
- **Environment:** Cursor, Claude Code, Codex, and other `SKILL.md`-compatible clients; Python standard library only for CLI scripts.
- **Links:** [Try the live checker](https://caseclose.github.io/human-format/) · [Source & installation](https://github.com/caseclose/human-format#readme) · [SKILL.md](https://github.com/caseclose/human-format/blob/main/SKILL.md)

### 📝 [Brain Dump](https://github.com/caseclose/brain-dump-skill)

> Say it casually, capture it concisely.

Organize scattered thoughts, todos, and progress updates incrementally into a workspace `BRAINDUMP.md`. No forms, no follow-up interrogation—updates only the relevant items per turn and replies concisely (ask for the full view whenever you want the complete list).

- **Try it:** `Remember: test Model A first for inference speedup, prep quarterly slides next week, and file expenses.` or `Expenses are done.`
- **Environment:** Any `SKILL.md`-compatible agent client; pure prompt skill with zero scripts or external dependencies.
- **Links:** [Source & installation](https://github.com/caseclose/brain-dump-skill#readme) · [SKILL.md](https://github.com/caseclose/brain-dump-skill/blob/main/SKILL.md) · [examples.md](https://github.com/caseclose/brain-dump-skill/blob/main/examples.md)

---

## Dashboards & Utilities

### 📊 [HTML Viewer](https://github.com/caseclose/html-viewer-skill)

Turn local tables (CSV/TSV), JSON/JSONL, logs, Markdown, images, and evaluation results into self-contained web pages or dashboards, served over a local HTTP server with optional LAN access.

- **Try it:** `python3 scripts/quick_view.py results.csv` or ask your agent to build an interactive evaluation dashboard from local files.
- **Environment:** Claude Code and other agents that support `SKILL.md` and Python scripts; Python 3.8+, standard library only.
- **Links:** [Source & installation](https://github.com/caseclose/html-viewer-skill#readme) · [SKILL.md](https://github.com/caseclose/html-viewer-skill/blob/main/SKILL.md)
- **Usage note:** The server binds to `0.0.0.0` without authentication by default. Use `--local-only` for loopback access or `--require-key` for an access key.

### ⚡ [GPU Occupy](https://github.com/caseclose/gpu_utl_occupy_skill)

Run controlled matrix-multiplication workloads on selected **NVIDIA GPUs (CUDA)**, **Cambricon MLUs**, or **Huawei Ascend NPUs**, with target average utilization, multi-device selection, background execution, and status queries. Includes a web monitoring dashboard for local and SSH-connected nodes with remote start/stop controls.

- **Try it:** `Check CUDA GPU status on this node with gpu-occupy.` or `./occupy_gpu 0,1 --pct 80`
- **Environment:** Codex, Claude Code, Cursor, OpenCode, CodeBuddy, and other Agent Skills clients, or standalone CLI use; Python 3 with vendor PyTorch/driver runtime.
- **Links:** [Source & usage](https://github.com/caseclose/gpu_utl_occupy_skill#readme) · [SKILL.md](https://github.com/caseclose/gpu_utl_occupy_skill/blob/main/SKILL.md) · [Web dashboard guide](https://github.com/caseclose/gpu_utl_occupy_skill/blob/main/references/dashboard.md)

---

## Getting started

1. Choose a skill above and open its source repository.
2. Follow that repository's README to install it into your agent's skill directory (e.g. `~/.agents/skills/`, `~/.claude/skills/`, `~/.cursor/skills/`, `~/.workbuddy/skills/`, or via `npx skills add` where supported) and grant any required permissions or dependencies.
3. Use each source repository for updates, releases, downloads, and issue reports.

## About this hub

This repository collects and indexes my open-source agent skills. Implementations, scripts, documentation, and releases are maintained in each skill's public repository. When adding or updating a skill, update both the overview table and category section here.

# CLAUDE.md

## Project Overview

**Enhanced-editing (增强编辑)** is an Obsidian plugin that provides enhanced text editing features for markdown notes. It includes bulk conversion of internal links, markdown/HTML syntax manipulation, intelligent bracket completion, smart paste for tables and code, blank line/space management, and syntax/punctuation correction.

- **Plugin ID:** `Enhanced-editing`
- **Version:** 0.6.4
- **Min Obsidian Version:** 0.14.0
- **Platform:** Desktop and Mobile

## Repository Structure

```
Enhanced-editing/
├── main.js          # Compiled/bundled plugin code (~4,750 lines)
├── manifest.json    # Obsidian plugin manifest
├── README.md        # User documentation (Chinese)
└── CLAUDE.md        # This file
```

This repository contains only the **distribution build** — the compiled `main.js` and `manifest.json`. There is no source TypeScript, no `package.json`, and no build tooling in this repo.

## Architecture

- **Entry point:** `main.js` — single bundled file
- **Plugin class:** `MyPlugin extends obsidian.Plugin`
- **Settings tab:** `editSettingsTab extends obsidian.PluginSettingTab`
- Settings are persisted via Obsidian's `loadData()` / `saveData()` API

## Code Conventions

- **Language:** All variable names, function names, comments, and strings are in **Chinese**
  - e.g., `获取编辑器信息()`, `转换内部链接()`, `智能符号()`
- **State management:** Module-level global variables track editor state (`当前光标`, `所选文本`, `笔记正文`, etc.)
- **Keyboard shortcuts:** Most commands use `Alt+<key>` bindings; some use `Ctrl+Shift` or `Mod`

## Installation (for testing)

1. Copy `main.js` and `manifest.json` to your Obsidian vault at `<vault>/.obsidian/plugins/ZH增强编辑/`
2. Enable the plugin in Obsidian Settings > Community Plugins
3. Or install via the **BRAT** plugin using `obsidian-canzi/Enhanced-editing`

## No Build/Test/Lint

This repository has no build system, test suite, or linter configuration. All development and compilation happen outside this repo. Changes are made directly to `main.js`.

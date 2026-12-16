# LLM Wiki —— Agent Skill

![LLM Wiki — Agent Skill](../assets/social-preview.png)

[English](../../README.md) · 简体中文 · [日本語](README.ja.md) · [한국어](README.ko.md) · [Français](README.fr.md) · [Português (BR)](README.pt-BR.md) · [Türkçe](README.tr.md) · [Bahasa Indonesia](README.id.md) · [Español](README.es.md) · [Tiếng Việt](README.vi.md)

> 直接在 VS Code Copilot Chat 中维护个人 LLM 驱动的知识库 —— 导入资料、提问、创建页面并检查 wiki 质量。

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](../../LICENSE)
[![Agent Skill](https://img.shields.io/badge/Agent-Skill-7c3aed.svg)](https://agentskills.io/specification)
[![Python](https://img.shields.io/badge/Python-3.8%2B-blue.svg)](https://www.python.org/)

## 功能特性

- 📥 **导入文档** —— 将 PDF、DOCX、XLSX、PPTX、图片和文本转为互联的 wiki 页面
- 💬 **自然语言问答** —— 基于 wiki 内容回答
- 📝 **创建与更新页面** —— “记录一下…”、“写一个关于…的页面”
- 🧹 **Lint / 审计** —— 发现孤立页面、断链、矛盾与缺失条目
- 🍎 **Apple Notes（及 OneNote）同步** —— macOS 上导出笔记
- 📦 **分组导入** —— 分块并总结超大文档
- 🗂️ **适用于任意项目/工作区** —— 通过 `config.yaml` 指定任意 wiki 根目录

## 使用方式

| 你说 | Copilot 执行 |
|------|--------------|
| `convert report.pdf` | 将二进制文件转为 Markdown 缓存 |
| `ingest report` | 从缓存/原始 Markdown 创建 wiki 页面 |
| `what does the wiki say about machine learning?` | 搜索并回答 |
| `write a page about Python basics` | 创建新页面 |
| `lint wiki` | 检查 wiki 质量 |
| `sync from Apple Notes` | 从 Apple Notes 导出笔记 |

## 安装

### 前置条件

- VS Code + GitHub Copilot Chat
- GitHub CLI ≥ 2.90（用于 `gh skill install`）
- Python 3.8+（首次使用时自动安装 `markitdown` 或 `docling`）
- Apple Notes 导入仅支持 macOS

### 方式 1 —— `gh skill install`（推荐）

```bash
cd /path/to/your-project
gh skill install taikt/llm-wiki-skill llm-wiki
# 或指定目录
gh skill install taikt/llm-wiki-skill llm-wiki --dir .github/skills
```

更新：

```bash
gh skill update taikt/llm-wiki-skill llm-wiki
gh skill update taikt/llm-wiki-skill llm-wiki --dir .github/skills
```

### 方式 2 —— 一键脚本（无需 gh CLI）

```bash
cd /path/to/your-project
bash <(curl -fsSL https://raw.githubusercontent.com/taikt/llm-wiki-skill/main/install.sh)
```

### 方式 3 —— 克隆仓库

```bash
git clone git@github.com:taikt/llm-wiki-skill.git
# 将 skills/llm-wiki 复制到项目的 .github/skills/ 或 .agents/
```

## 配置

编辑 `.github/skills/llm-wiki/config.yaml` 设置你的 wiki 路径：

```yaml
venv: ~/code/venv          # 可选
converter: docling         # markitdown（快）| docling（适合扫描 PDF）

projects:
  - name: default
    root: /path/to/your/wiki
    description: Your main wiki
```

## 项目结构

```
llm-wiki-skill/
├── skills/llm-wiki/
│   ├── SKILL.md
│   ├── config.yaml
│   └── scripts/
│       ├── convert.py
│       ├── ingest_cached.py
│       ├── ingest_grouped.py
│       └── notes_export.py
├── install.sh
├── docs/
├── LICENSE
└── CONTRIBUTING.md
```

## Wiki 目录结构

```
<root>/
├── raw/                  # 原始文档（不可变）
├── .llm-wiki/cached/     # 转换缓存
└── wiki/                 # wiki 页面（= Obsidian 库）
    ├── index.md
    └── log.md
```

## 参与贡献

欢迎贡献！请阅读 [CONTRIBUTING.md](../../CONTRIBUTING.md) 了解工作流程与规范。

## 许可证

基于 [MIT 许可证](../../LICENSE) 发布。

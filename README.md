# LLM Wiki — Agent Skill

![LLM Wiki — Agent Skill](docs/assets/social-preview.png)

English · [简体中文](docs/i18n/README.zh-CN.md) · [日本語](docs/i18n/README.ja.md) · [한국어](docs/i18n/README.ko.md) · [Français](docs/i18n/README.fr.md) · [Português (BR)](docs/i18n/README.pt-BR.md) · [Türkçe](docs/i18n/README.tr.md) · [Bahasa Indonesia](docs/i18n/README.id.md) · [Español](docs/i18n/README.es.md) · [Tiếng Việt](docs/i18n/README.vi.md)

> Maintain a personal, LLM-powered wiki directly from VS Code Copilot Chat — ingest sources, ask questions, create pages, and lint your knowledge base.

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Agent Skill](https://img.shields.io/badge/Agent-Skill-7c3aed.svg)](https://agentskills.io/specification)
[![Python](https://img.shields.io/badge/Python-3.8%2B-blue.svg)](https://www.python.org/)
[![VS Code](https://img.shields.io/badge/VS%20Code-Copilot%20Chat-007acc.svg)](https://code.visualstudio.com/)

## Features

- 📥 **Ingest documents** — turn PDF, DOCX, XLSX, PPTX, images and text into interlinked wiki pages
- 💬 **Query in natural language** — ask Copilot and get answers grounded in your wiki
- 📝 **Create & update pages** — "note that…", "write a page about…"
- 🧹 **Lint / audit** — find orphan pages, broken links, contradictions, and missing entries
- 🍎 **Apple Notes (and OneNote) sync** — export notes into your wiki on macOS
- 📦 **Grouped ingest** — chunk and summarize very large source documents
- 🗂️ **Any project, any workspace** — point the skill at any wiki root via `config.yaml`

## How It Works

The skill follows the *LLM Wiki* pattern: source documents are converted to Markdown, ingested into structured wiki pages, and cross-linked with `[[WikiLinks]]`. Your `wiki/` folder is a plain Markdown vault (Obsidian-compatible).

| You say | Copilot does |
|---------|--------------|
| `convert report.pdf` | Converts a binary file → Markdown cache |
| `ingest report` | Creates wiki pages from cached/raw Markdown |
| `what does the wiki say about machine learning?` | Searches and answers |
| `write a page about Python basics` | Creates a new page |
| `lint wiki` | Checks wiki quality |
| `sync from Apple Notes` | Exports notes from Apple Notes |

## Installation

### Prerequisites

- VS Code + GitHub Copilot Chat
- GitHub CLI ≥ 2.90 (`gh --version`) for `gh skill install`
- Python 3.8+ (for document conversion; `markitdown` or `docling` is auto-installed on first use)
- macOS only for Apple Notes ingestion

### Option 1 — `gh skill install` (recommended)

```bash
cd /path/to/your-project

# Default location (.agents/)
gh skill install taikt/llm-wiki-skill llm-wiki

# Or specify a custom directory
gh skill install taikt/llm-wiki-skill llm-wiki --dir .github/skills
```

To update:

```bash
# If installed to the default location
gh skill update taikt/llm-wiki-skill llm-wiki

# If installed with --dir, use the same flag
gh skill update taikt/llm-wiki-skill llm-wiki --dir .github/skills

# Alternatively, re-run install (overwrites existing files)
gh skill install taikt/llm-wiki-skill llm-wiki --dir .github/skills
```

> ⚠️ **Note:** `gh` CLI ≥ 2.90 installs skills into `.agents/` by default.
> Use `--dir .github/skills` to keep skills in the legacy location.
> VS Code Copilot scans **both** directories, so skills work from either location.

Then edit the config file and set your wiki root path.

### Option 2 — Manual install script (no `gh` CLI needed)

```bash
cd /path/to/your-project
bash <(curl -fsSL https://raw.githubusercontent.com/taikt/llm-wiki-skill/main/install.sh)
```

This installs to `.github/skills/llm-wiki/` (legacy location). If `.agents/` already exists in
your project, the script also creates a symlink `.agents/llm-wiki → ../.github/skills/llm-wiki/` so
Copilot can find the skill from either path.

### Option 3 — Clone the repo

```bash
git clone git@github.com:taikt/llm-wiki-skill.git
# Copy skills/llm-wiki into your project's .github/skills/ or .agents/
```

## Configuration

Open `.github/skills/llm-wiki/config.yaml` (or `.agents/llm-wiki/config.yaml`) and set the `root`
path to your wiki directory:

```yaml
venv: ~/code/venv          # optional Python virtualenv
converter: docling         # markitdown (default, fast) | docling (better for scanned PDFs)

projects:
  - name: default
    root: /path/to/your/wiki    # ← change this
    description: Your main wiki
```

## Project Structure

```
llm-wiki-skill/
├── skills/llm-wiki/
│   ├── SKILL.md              # Skill definition & workflows
│   ├── config.yaml           # Wiki projects + converter settings
│   └── scripts/
│       ├── convert.py        # Documents → Markdown cache
│       ├── ingest_cached.py  # Ingest from converted cache
│       ├── ingest_grouped.py # Grouped ingest for large documents
│       └── notes_export.py   # Apple Notes → Markdown export
├── install.sh                # One-command installer
├── docs/                     # Localized READMEs + social preview
├── LICENSE                   # MIT License
└── CONTRIBUTING.md           # Contribution guide
```

## Wiki Folder Structure

```
<root>/
├── raw/                  # Source documents (immutable)
├── .llm-wiki/cached/     # Converted file cache
└── wiki/                 # Wiki pages (= Obsidian vault)
    ├── index.md          # Table of contents
    └── log.md            # Change history
```

## Contributing

Contributions are welcome! Please read [CONTRIBUTING.md](CONTRIBUTING.md) for the workflow, conventions, and how to run checks before opening a pull request.

## Related projects

More open-source projects by the same author:

| Project | What it is |
|---|---|
| [Javis Notebook](https://github.com/taikt/javis-notebook) | Open-source NotebookLM alternative — upload documents, RAG chat with citations (FastAPI + React) |
| [wiki-llm](https://github.com/taikt/wiki-llm) | LLM-powered personal wiki with hybrid RAG — web app, Electron desktop app and VS Code extension |
| [free-llm-picker](https://github.com/taikt/free-llm-picker) | VS Code extension: use free LLM providers (OpenRouter, Groq, Gemini, NVIDIA NIM…) inside Copilot Chat |
| [cpp-executor](https://github.com/taikt/cpp-executor) | High-performance C++20 event loop framework — messages, timers, promises and coroutines |

---

## License

Released under the [MIT License](LICENSE). Free for personal and commercial use.

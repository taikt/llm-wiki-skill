# LLM Wiki — Agent Skill

![LLM Wiki — Agent Skill](../assets/social-preview.png)

[English](../../README.md) · [简体中文](README.zh-CN.md) · 日本語 · [한국어](README.ko.md) · [Français](README.fr.md) · [Português (BR)](README.pt-BR.md) · [Türkçe](README.tr.md) · [Bahasa Indonesia](README.id.md) · [Español](README.es.md) · [Tiếng Việt](README.vi.md)

> VS Code Copilot Chat から、LLM 搭載の個人 wiki を直接メンテナンス — 資料の取り込み、質問、ページ作成、wiki の品質チェック。

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](../../LICENSE)
[![Agent Skill](https://img.shields.io/badge/Agent-Skill-7c3aed.svg)](https://agentskills.io/specification)
[![Python](https://img.shields.io/badge/Python-3.8%2B-blue.svg)](https://www.python.org/)

## 機能

- 📥 **ドキュメント取り込み** — PDF、DOCX、XLSX、PPTX、画像、テキストを相互リンクされた wiki ページに変換
- 💬 **自然言語クエリ** — wiki に基づいて回答
- 📝 **ページ作成・更新** — 「メモして…」「〜について書いて」
- 🧹 **Lint / 監査** — 孤立ページ、リンク切れ、矛盾、抜けを検出
- 🍎 **Apple Notes（および OneNote）同期** — macOS でノートをエクスポート
- 📦 **グループ取り込み** — 巨大な資料を分割して要約
- 🗂️ **任意のプロジェクト / ワークスペース** — `config.yaml` で wiki ルートを指定

## 使い方

| あなたの指示 | Copilot の動作 |
|------|--------------|
| `convert report.pdf` | バイナリを Markdown キャッシュへ変換 |
| `ingest report` | キャッシュ/生 Markdown から wiki ページを作成 |
| `what does the wiki say about machine learning?` | 検索して回答 |
| `write a page about Python basics` | 新規ページを作成 |
| `lint wiki` | wiki の品質をチェック |
| `sync from Apple Notes` | Apple Notes からエクスポート |

## インストール

### 前提

- VS Code + GitHub Copilot Chat
- GitHub CLI ≥ 2.90（`gh skill install` 用）
- Python 3.8+（初回利用時に `markitdown` または `docling` を自動インストール）
- Apple Notes 取り込みは macOS のみ

### 方法 1 — `gh skill install`（推奨）

```bash
cd /path/to/your-project
gh skill install taikt/llm-wiki-skill llm-wiki
# またはディレクトリ指定
gh skill install taikt/llm-wiki-skill llm-wiki --dir .github/skills
```

更新:

```bash
gh skill update taikt/llm-wiki-skill llm-wiki
gh skill update taikt/llm-wiki-skill llm-wiki --dir .github/skills
```

### 方法 2 — インストールスクリプト（gh CLI 不要）

```bash
cd /path/to/your-project
bash <(curl -fsSL https://raw.githubusercontent.com/taikt/llm-wiki-skill/main/install.sh)
```

### 方法 3 — リポジトリをクローン

```bash
git clone git@github.com:taikt/llm-wiki-skill.git
# skills/llm-wiki をプロジェクトの .github/skills/ または .agents/ にコピー
```

## 設定

`.github/skills/llm-wiki/config.yaml` を開き、`root` を wiki ディレクトリに設定します:

```yaml
venv: ~/code/venv          # 任意
converter: docling         # markitdown（高速）| docling（スキャン PDF 向け）

projects:
  - name: default
    root: /path/to/your/wiki
    description: Your main wiki
```

## プロジェクト構成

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

## Wiki フォルダ構成

```
<root>/
├── raw/                  # 元資料（不変）
├── .llm-wiki/cached/     # 変換キャッシュ
└── wiki/                 # wiki ページ（= Obsidian 保管庫）
    ├── index.md
    └── log.md
```

## コントリビューション

コントリビューションを歓迎します！[CONTRIBUTING.md](../../CONTRIBUTING.md) をご覧ください。

## ライセンス

[MIT ライセンス](../../LICENSE) の下で公開されています。

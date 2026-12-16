# LLM Wiki — Agent Skill

![LLM Wiki — Agent Skill](../assets/social-preview.png)

[English](../../README.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · Français · [Português (BR)](README.pt-BR.md) · [Türkçe](README.tr.md) · [Bahasa Indonesia](README.id.md) · [Español](README.es.md) · [Tiếng Việt](README.vi.md)

> Maintenez un wiki personnel propulsé par LLM directement depuis VS Code Copilot Chat — ingérez des sources, posez des questions, créez des pages et auditez votre base de connaissances.

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](../../LICENSE)
[![Agent Skill](https://img.shields.io/badge/Agent-Skill-7c3aed.svg)](https://agentskills.io/specification)
[![Python](https://img.shields.io/badge/Python-3.8%2B-blue.svg)](https://www.python.org/)

## Fonctionnalités

- 📥 **Ingestion de documents** — transforme PDF, DOCX, XLSX, PPTX, images et texte en pages wiki interconnectées
- 💬 **Requêtes en langage naturel** — posez une question, obtenez une réponse fondée sur le wiki
- 📝 **Créer / mettre à jour des pages** — « note que… », « écris une page sur… »
- 🧹 **Lint / audit** — pages orphelines, liens cassés, contradictions, entrées manquantes
- 🍎 **Synchronisation Apple Notes (et OneNote)** — exporte vos notes sur macOS
- 📦 **Ingestion groupée** — découper et résumer de très gros documents
- 🗂️ **Tout projet, tout espace de travail** — pointez le skill vers n'importe quel wiki via `config.yaml`

## Utilisation

| Vous dites | Copilot fait |
|---------|-------------|
| `convert report.pdf` | Convertit un fichier binaire → cache Markdown |
| `ingest report` | Crée des pages wiki depuis le cache/Markdown brut |
| `what does the wiki say about machine learning?` | Cherche et répond |
| `write a page about Python basics` | Crée une nouvelle page |
| `lint wiki` | Vérifie la qualité du wiki |
| `sync from Apple Notes` | Exporte les notes d'Apple Notes |

## Installation

### Prérequis

- VS Code + GitHub Copilot Chat
- GitHub CLI ≥ 2.90 (`gh skill install`)
- Python 3.8+ (`markitdown` ou `docling` installé automatiquement au premier usage)
- macOS uniquement pour l'ingestion Apple Notes

### Option 1 — `gh skill install` (recommandé)

```bash
cd /path/to/your-project
gh skill install taikt/llm-wiki-skill llm-wiki
# ou un dossier personnalisé
gh skill install taikt/llm-wiki-skill llm-wiki --dir .github/skills
```

Mise à jour :

```bash
gh skill update taikt/llm-wiki-skill llm-wiki
gh skill update taikt/llm-wiki-skill llm-wiki --dir .github/skills
```

### Option 2 — Script d'installation (sans gh CLI)

```bash
cd /path/to/your-project
bash <(curl -fsSL https://raw.githubusercontent.com/taikt/llm-wiki-skill/main/install.sh)
```

### Option 3 — Cloner le dépôt

```bash
git clone git@github.com:taikt/llm-wiki-skill.git
# Copiez skills/llm-wiki dans le .github/skills/ ou .agents/ de votre projet
```

## Configuration

Ouvrez `.github/skills/llm-wiki/config.yaml` et définissez `root` sur votre dossier wiki :

```yaml
venv: ~/code/venv          # optionnel
converter: docling         # markitdown (rapide) | docling (PDF scannés)

projects:
  - name: default
    root: /path/to/your/wiki
    description: Your main wiki
```

## Structure du projet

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

## Structure du dossier wiki

```
<root>/
├── raw/                  # Documents sources (immuables)
├── .llm-wiki/cached/     # Cache de conversion
└── wiki/                 # Pages wiki (= coffre Obsidian)
    ├── index.md
    └── log.md
```

## Contribuer

Les contributions sont les bienvenues ! Consultez [CONTRIBUTING.md](../../CONTRIBUTING.md).

## Licence

Publié sous la [licence MIT](../../LICENSE).

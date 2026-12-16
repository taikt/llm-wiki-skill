# LLM Wiki — Agent Skill

![LLM Wiki — Agent Skill](../assets/social-preview.png)

[English](../../README.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Français](README.fr.md) · Português (BR) · [Türkçe](README.tr.md) · [Bahasa Indonesia](README.id.md) · [Español](README.es.md) · [Tiếng Việt](README.vi.md)

> Mantenha uma wiki pessoal com LLM direto do VS Code Copilot Chat — ingira fontes, faça perguntas, crie páginas e audite sua base de conhecimento.

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](../../LICENSE)
[![Agent Skill](https://img.shields.io/badge/Agent-Skill-7c3aed.svg)](https://agentskills.io/specification)
[![Python](https://img.shields.io/badge/Python-3.8%2B-blue.svg)](https://www.python.org/)

## Funcionalidades

- 📥 **Ingestão de documentos** — transforma PDF, DOCX, XLSX, PPTX, imagens e texto em páginas wiki interligadas
- 💬 **Consultas em linguagem natural** — pergunte e receba respostas baseadas na wiki
- 📝 **Criar/atualizar páginas** — "anote que…", "escreva uma página sobre…"
- 🧹 **Lint / auditoria** — páginas órfãs, links quebrados, contradições, entradas ausentes
- 🍎 **Sincronização Apple Notes (e OneNote)** — exporta notas no macOS
- 📦 **Ingestão agrupada** — divide e resume documentos muito grandes
- 🗂️ **Qualquer projeto, qualquer workspace** — aponte para qualquer wiki via `config.yaml`

## Uso

| Você diz | O Copilot faz |
|---------|-------------|
| `convert report.pdf` | Converte arquivo binário → cache Markdown |
| `ingest report` | Cria páginas wiki do cache/Markdown bruto |
| `what does the wiki say about machine learning?` | Pesquisa e responde |
| `write a page about Python basics` | Cria uma nova página |
| `lint wiki` | Verifica a qualidade da wiki |
| `sync from Apple Notes` | Exporta notas do Apple Notes |

## Instalação

### Pré-requisitos

- VS Code + GitHub Copilot Chat
- GitHub CLI ≥ 2.90 (`gh skill install`)
- Python 3.8+ (`markitdown` ou `docling` instalado automaticamente no primeiro uso)
- Apenas macOS para ingestão do Apple Notes

### Opção 1 — `gh skill install` (recomendado)

```bash
cd /path/to/your-project
gh skill install taikt/llm-wiki-skill llm-wiki
# ou um diretório customizado
gh skill install taikt/llm-wiki-skill llm-wiki --dir .github/skills
```

Atualizar:

```bash
gh skill update taikt/llm-wiki-skill llm-wiki
gh skill update taikt/llm-wiki-skill llm-wiki --dir .github/skills
```

### Opção 2 — Script de instalação (sem gh CLI)

```bash
cd /path/to/your-project
bash <(curl -fsSL https://raw.githubusercontent.com/taikt/llm-wiki-skill/main/install.sh)
```

### Opção 3 — Clonar o repositório

```bash
git clone git@github.com:taikt/llm-wiki-skill.git
# Copie skills/llm-wiki para .github/skills/ ou .agents/ do seu projeto
```

## Configuração

Abra `.github/skills/llm-wiki/config.yaml` e defina `root` para o seu diretório wiki:

```yaml
venv: ~/code/venv          # opcional
converter: docling         # markitdown (rápido) | docling (PDFs escaneados)

projects:
  - name: default
    root: /path/to/your/wiki
    description: Your main wiki
```

## Estrutura do projeto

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

## Estrutura da pasta wiki

```
<root>/
├── raw/                  # Documentos de origem (imutáveis)
├── .llm-wiki/cached/     # Cache de conversão
└── wiki/                 # Páginas wiki (= cofre Obsidian)
    ├── index.md
    └── log.md
```

## Como contribuir

Contribuições são bem-vindas! Leia o [CONTRIBUTING.md](../../CONTRIBUTING.md).

## Licença

Publicado sob a [Licença MIT](../../LICENSE).

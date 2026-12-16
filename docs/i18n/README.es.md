# LLM Wiki — Agent Skill

![LLM Wiki — Agent Skill](../assets/social-preview.png)

[English](../../README.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Français](README.fr.md) · [Português (BR)](README.pt-BR.md) · [Türkçe](README.tr.md) · [Bahasa Indonesia](README.id.md) · Español · [Tiếng Việt](README.vi.md)

> Mantén una wiki personal impulsada por LLM directamente desde VS Code Copilot Chat — importa fuentes, pregunta, crea páginas y audita tu base de conocimiento.

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](../../LICENSE)
[![Agent Skill](https://img.shields.io/badge/Agent-Skill-7c3aed.svg)](https://agentskills.io/specification)
[![Python](https://img.shields.io/badge/Python-3.8%2B-blue.svg)](https://www.python.org/)

## Características

- 📥 **Ingesta de documentos** — convierte PDF, DOCX, XLSX, PPTX, imágenes y texto en páginas wiki interconectadas
- 💬 **Consultas en lenguaje natural** — pregunta y obtén respuestas basadas en la wiki
- 📝 **Crear y actualizar páginas** — «anota que…», «escribe una página sobre…»
- 🧹 **Lint / auditoría** — páginas huérfanas, enlaces rotos, contradicciones, entradas faltantes
- 🍎 **Sincronización con Apple Notes (y OneNote)** — exporta notas en macOS
- 📦 **Ingesta agrupada** — divide y resume documentos muy grandes
- 🗂️ **Cualquier proyecto, cualquier workspace** — apunta a cualquier wiki mediante `config.yaml`

## Uso

| Tú dices | Copilot hace |
|---------|-------------|
| `convert report.pdf` | Convierte un archivo binario → caché Markdown |
| `ingest report` | Crea páginas wiki desde la caché/Markdown bruto |
| `what does the wiki say about machine learning?` | Busca y responde |
| `write a page about Python basics` | Crea una nueva página |
| `lint wiki` | Comprueba la calidad de la wiki |
| `sync from Apple Notes` | Exporta notas de Apple Notes |

## Instalación

### Requisitos

- VS Code + GitHub Copilot Chat
- GitHub CLI ≥ 2.90 (`gh skill install`)
- Python 3.8+ (`markitdown` o `docling` se instala automáticamente en el primer uso)
- Solo macOS para la ingesta de Apple Notes

### Opción 1 — `gh skill install` (recomendado)

```bash
cd /path/to/your-project
gh skill install taikt/llm-wiki-skill llm-wiki
# o un directorio personalizado
gh skill install taikt/llm-wiki-skill llm-wiki --dir .github/skills
```

Actualizar:

```bash
gh skill update taikt/llm-wiki-skill llm-wiki
gh skill update taikt/llm-wiki-skill llm-wiki --dir .github/skills
```

### Opción 2 — Script de instalación (sin gh CLI)

```bash
cd /path/to/your-project
bash <(curl -fsSL https://raw.githubusercontent.com/taikt/llm-wiki-skill/main/install.sh)
```

### Opción 3 — Clonar el repositorio

```bash
git clone git@github.com:taikt/llm-wiki-skill.git
# Copia skills/llm-wiki en el .github/skills/ o .agents/ de tu proyecto
```

## Configuración

Abre `.github/skills/llm-wiki/config.yaml` y define `root` a tu carpeta wiki:

```yaml
venv: ~/code/venv          # opcional
converter: docling         # markitdown (rápido) | docling (PDF escaneados)

projects:
  - name: default
    root: /path/to/your/wiki
    description: Your main wiki
```

## Estructura del proyecto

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

## Estructura de la carpeta wiki

```
<root>/
├── raw/                  # Documentos fuente (inmutables)
├── .llm-wiki/cached/     # Caché de conversión
└── wiki/                 # Páginas wiki (= bóveda Obsidian)
    ├── index.md
    └── log.md
```

## Contribuir

¡Las contribuciones son bienvenidas! Lee [CONTRIBUTING.md](../../CONTRIBUTING.md).

## Licencia

Publicado bajo la [Licencia MIT](../../LICENSE).

# LLM Wiki — Agent Skill

![LLM Wiki — Agent Skill](../assets/social-preview.png)

[English](../../README.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Français](README.fr.md) · [Português (BR)](README.pt-BR.md) · [Türkçe](README.tr.md) · Bahasa Indonesia · [Español](README.es.md) · [Tiếng Việt](README.vi.md)

> Kelola wiki pribadi bertenaga LLM langsung dari VS Code Copilot Chat — impor sumber, bertanya, buat halaman, dan audit basis pengetahuan Anda.

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](../../LICENSE)
[![Agent Skill](https://img.shields.io/badge/Agent-Skill-7c3aed.svg)](https://agentskills.io/specification)
[![Python](https://img.shields.io/badge/Python-3.8%2B-blue.svg)](https://www.python.org/)

## Fitur

- 📥 **Impor dokumen** — ubah PDF, DOCX, XLSX, PPTX, gambar, dan teks menjadi halaman wiki yang saling tertaut
- 💬 **Kueri bahasa alami** — tanyakan dan dapatkan jawaban berdasarkan wiki
- 📝 **Buat/perbarui halaman** — "catat bahwa…", "tulis halaman tentang…"
- 🧹 **Lint / audit** — halaman yatim, tautan rusak, kontradiksi, entri hilang
- 🍎 **Sinkronisasi Apple Notes (dan OneNote)** — ekspor catatan di macOS
- 📦 **Impor berkelompok** — memecah dan merangkum dokumen yang sangat besar
- 🗂️ **Proyek / workspace apa pun** — arahkan ke wiki mana pun lewat `config.yaml`

## Penggunaan

| Anda berkata | Copilot melakukan |
|---------|-------------|
| `convert report.pdf` | Mengubah file biner → cache Markdown |
| `ingest report` | Membuat halaman wiki dari cache/Markdown mentah |
| `what does the wiki say about machine learning?` | Mencari dan menjawab |
| `write a page about Python basics` | Membuat halaman baru |
| `lint wiki` | Memeriksa kualitas wiki |
| `sync from Apple Notes` | Mengekspor catatan dari Apple Notes |

## Instalasi

### Prasyarat

- VS Code + GitHub Copilot Chat
- GitHub CLI ≥ 2.90 (untuk `gh skill install`)
- Python 3.8+ (`markitdown` atau `docling` dipasang otomatis saat pertama dipakai)
- Hanya macOS untuk impor Apple Notes

### Opsi 1 — `gh skill install` (disarankan)

```bash
cd /path/to/your-project
gh skill install taikt/llm-wiki-skill llm-wiki
# atau direktori kustom
gh skill install taikt/llm-wiki-skill llm-wiki --dir .github/skills
```

Memperbarui:

```bash
gh skill update taikt/llm-wiki-skill llm-wiki
gh skill update taikt/llm-wiki-skill llm-wiki --dir .github/skills
```

### Opsi 2 — Skrip instalasi (tanpa gh CLI)

```bash
cd /path/to/your-project
bash <(curl -fsSL https://raw.githubusercontent.com/taikt/llm-wiki-skill/main/install.sh)
```

### Opsi 3 — Kloning repositori

```bash
git clone git@github.com:taikt/llm-wiki-skill.git
# Salin skills/llm-wiki ke .github/skills/ atau .agents/ proyek Anda
```

## Konfigurasi

Buka `.github/skills/llm-wiki/config.yaml` dan atur `root` ke direktori wiki Anda:

```yaml
venv: ~/code/venv          # opsional
converter: docling         # markitdown (cepat) | docling (PDF hasil pindai)

projects:
  - name: default
    root: /path/to/your/wiki
    description: Your main wiki
```

## Struktur Proyek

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

## Struktur folder wiki

```
<root>/
├── raw/                  # Dokumen sumber (tidak berubah)
├── .llm-wiki/cached/     # Cache konversi
└── wiki/                 # Halaman wiki (= vault Obsidian)
    ├── index.md
    └── log.md
```

## Berkontribusi

Kontribusi sangat diterima! Baca [CONTRIBUTING.md](../../CONTRIBUTING.md).

## Lisensi

Dirilis di bawah [Lisensi MIT](../../LICENSE).

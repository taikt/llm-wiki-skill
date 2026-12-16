# LLM Wiki — Agent Skill

![LLM Wiki — Agent Skill](../assets/social-preview.png)

[English](../../README.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Français](README.fr.md) · [Português (BR)](README.pt-BR.md) · [Türkçe](README.tr.md) · [Bahasa Indonesia](README.id.md) · [Español](README.es.md) · Tiếng Việt

> Duy trì wiki cá nhân bật bằng LLM ngay trong VS Code Copilot Chat — nhập tài liệu, đặt câu hỏi, tạo trang và kiểm tra chất lượng wiki.

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](../../LICENSE)
[![Agent Skill](https://img.shields.io/badge/Agent-Skill-7c3aed.svg)](https://agentskills.io/specification)
[![Python](https://img.shields.io/badge/Python-3.8%2B-blue.svg)](https://www.python.org/)

## Tính năng

- 📥 **Nhập tài liệu** — chuyển PDF, DOCX, XLSX, PPTX, ảnh và text thành các trang wiki liên kết
- 💬 **Hỏi đáp ngôn ngữ tự nhiên** — câu trả lời dựa trên nội dung wiki
- 📝 **Tạo & cập nhật trang** — "ghi chú rằng…", "viết trang về…"
- 🧹 **Lint / kiểm tra** — phát hiện trang mồ côi, liên kết hỏng, mâu thuẫn, mục thiếu
- 🍎 **Đồng bộ Apple Notes (và OneNote)** — xuất ghi chú trên macOS
- 📦 **Nhập theo nhóm** — chia nhỏ và tóm tắt tài liệu rất lớn
- 🗂️ **Bất kỳ dự án / workspace nào** — trỏ tới wiki bất kỳ qua `config.yaml`

## Cách sử dụng

| Bạn nói | Copilot làm |
|---------|-------------|
| `convert report.pdf` | Chuyển tệp nhị phân → cache Markdown |
| `ingest report` | Tạo trang wiki từ cache/Markdown gốc |
| `what does the wiki say about machine learning?` | Tìm và trả lời |
| `write a page about Python basics` | Tạo trang mới |
| `lint wiki` | Kiểm tra chất lượng wiki |
| `sync from Apple Notes` | Xuất ghi chú từ Apple Notes |

## Cài đặt

### Yêu cầu

- VS Code + GitHub Copilot Chat
- GitHub CLI ≥ 2.90 (cho `gh skill install`)
- Python 3.8+ (`markitdown` hoặc `docling` tự động cài lần đầu sử dụng)
- Nhập Apple Notes chỉ trên macOS

### Cách 1 — `gh skill install` (khuyến nghị)

```bash
cd /path/to/your-project
gh skill install taikt/llm-wiki-skill llm-wiki
# hoặc thư mục tuỳ chọn
gh skill install taikt/llm-wiki-skill llm-wiki --dir .github/skills
```

Cập nhật:

```bash
gh skill update taikt/llm-wiki-skill llm-wiki
gh skill update taikt/llm-wiki-skill llm-wiki --dir .github/skills
```

### Cách 2 — Script cài đặt (không cần gh CLI)

```bash
cd /path/to/your-project
bash <(curl -fsSL https://raw.githubusercontent.com/taikt/llm-wiki-skill/main/install.sh)
```

### Cách 3 — Clone repo

```bash
git clone git@github.com:taikt/llm-wiki-skill.git
# Chép skills/llm-wiki vào .github/skills/ hoặc .agents/ của dự án
```

## Cấu hình

Mở `.github/skills/llm-wiki/config.yaml` và đặt `root` tới thư mục wiki của bạn:

```yaml
venv: ~/code/venv          # tuỳ chọn
converter: docling         # markitdown (nhanh) | docling (PDF scan)

projects:
  - name: default
    root: /path/to/your/wiki
    description: Your main wiki
```

## Cấu trúc dự án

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

## Cấu trúc thư mục wiki

```
<root>/
├── raw/                  # Tài liệu gốc (bất biến)
├── .llm-wiki/cached/     # Cache chuyển đổi
└── wiki/                 # Trang wiki (= vault Obsidian)
    ├── index.md
    └── log.md
```

## Đóng góp

Rất hoan nghênh đóng góp! Vui lòng đọc [CONTRIBUTING.md](../../CONTRIBUTING.md).

## Giấy phép

Phát hành theo [Giấy phép MIT](../../LICENSE).

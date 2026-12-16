# LLM Wiki — Agent Skill

![LLM Wiki — Agent Skill](../assets/social-preview.png)

[English](../../README.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Français](README.fr.md) · [Português (BR)](README.pt-BR.md) · Türkçe · [Bahasa Indonesia](README.id.md) · [Español](README.es.md) · [Tiếng Việt](README.vi.md)

> LLM destekli kişisel wiki'yi doğrudan VS Code Copilot Chat içinden yönetin — kaynak içe aktarın, soru sorun, sayfa oluşturun ve bilgi tabanınızı denetleyin.

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](../../LICENSE)
[![Agent Skill](https://img.shields.io/badge/Agent-Skill-7c3aed.svg)](https://agentskills.io/specification)
[![Python](https://img.shields.io/badge/Python-3.8%2B-blue.svg)](https://www.python.org/)

## Özellikler

- 📥 **Belge içe aktarma** — PDF, DOCX, XLSX, PPTX, görsel ve metni birbirine bağlı wiki sayfalarına dönüştürür
- 💬 **Doğal dil sorguları** — wiki'ye dayalı yanıtlar alın
- 📝 **Sayfa oluşturma/güncelleme** — "not et ki…", "…hakkında bir sayfa yaz"
- 🧹 **Lint / denetim** — yalnız sayfalar, kırık bağlantılar, çelişkiler, eksik girdiler
- 🍎 **Apple Notes (ve OneNote) senkronizasyonu** — macOS'ta notları dışa aktarır
- 📦 **Gruplu içe aktarma** — çok büyük belgeleri parçalayıp özetler
- 🗂️ **Her proje / çalışma alanı** — `config.yaml` ile herhangi bir wiki kökünü gösterin

## Kullanım

| Siz dersiniz | Copilot yapar |
|---------|-------------|
| `convert report.pdf` | İkili dosyayı Markdown önbelleğe dönüştürür |
| `ingest report` | Önbellek/ham Markdown'dan wiki sayfası oluşturur |
| `what does the wiki say about machine learning?` | Arar ve yanıtlar |
| `write a page about Python basics` | Yeni sayfa oluşturur |
| `lint wiki` | Wiki kalitesini denetler |
| `sync from Apple Notes` | Apple Notes'tan dışa aktarır |

## Kurulum

### Ön koşullar

- VS Code + GitHub Copilot Chat
- GitHub CLI ≥ 2.90 (`gh skill install` için)
- Python 3.8+ (ilk kullanımda `markitdown` veya `docling` otomatik kurulur)
- Apple Notes içe aktarma yalnızca macOS

### Seçenek 1 — `gh skill install` (önerilen)

```bash
cd /path/to/your-project
gh skill install taikt/llm-wiki-skill llm-wiki
# veya özel dizin
gh skill install taikt/llm-wiki-skill llm-wiki --dir .github/skills
```

Güncelleme:

```bash
gh skill update taikt/llm-wiki-skill llm-wiki
gh skill update taikt/llm-wiki-skill llm-wiki --dir .github/skills
```

### Seçenek 2 — Kurulum betiği (gh CLI gerekmez)

```bash
cd /path/to/your-project
bash <(curl -fsSL https://raw.githubusercontent.com/taikt/llm-wiki-skill/main/install.sh)
```

### Seçenek 3 — Depoyu klonlayın

```bash
git clone git@github.com:taikt/llm-wiki-skill.git
# skills/llm-wiki klasörünü projenizin .github/skills/ veya .agents/ altına kopyalayın
```

## Yapılandırma

`.github/skills/llm-wiki/config.yaml` dosyasını açın ve `root` değerini wiki klasörünüze ayarlayın:

```yaml
venv: ~/code/venv          # isteğe bağlı
converter: docling         # markitdown (hızlı) | docling (taranmış PDF)

projects:
  - name: default
    root: /path/to/your/wiki
    description: Your main wiki
```

## Proje Yapısı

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

## Wiki klasör yapısı

```
<root>/
├── raw/                  # Kaynak belgeler (değişmez)
├── .llm-wiki/cached/     # Dönüştürme önbelleği
└── wiki/                 # Wiki sayfaları (= Obsidian kasası)
    ├── index.md
    └── log.md
```

## Katkıda Bulunma

Katkılarınızı bekliyoruz! [CONTRIBUTING.md](../../CONTRIBUTING.md) dosyasına bakın.

## Lisans

[MIT Lisansı](../../LICENSE) altında yayınlanmıştır.

# LLM Wiki — Agent Skill

![LLM Wiki — Agent Skill](../assets/social-preview.png)

[English](../../README.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md) · 한국어 · [Français](README.fr.md) · [Português (BR)](README.pt-BR.md) · [Türkçe](README.tr.md) · [Bahasa Indonesia](README.id.md) · [Español](README.es.md) · [Tiếng Việt](README.vi.md)

> VS Code Copilot Chat에서 LLM 기반 개인 위키를 직접 유지 관리 — 자료 수집, 질문, 페이지 작성, 위키 품질 점검.

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](../../LICENSE)
[![Agent Skill](https://img.shields.io/badge/Agent-Skill-7c3aed.svg)](https://agentskills.io/specification)
[![Python](https://img.shields.io/badge/Python-3.8%2B-blue.svg)](https://www.python.org/)

## 기능

- 📥 **문서 수집** — PDF, DOCX, XLSX, PPTX, 이미지, 텍스트를 상호 링크된 위키 페이지로 변환
- 💬 **자연어 질의** — 위키를 근거로 답변
- 📝 **페이지 생성·수정** — "메모해줘…", "…에 대해 써줘"
- 🧹 **Lint / 감사** — 고립 페이지, 끊긴 링크, 모순, 누락 항목 탐지
- 🍎 **Apple Notes(및 OneNote) 동기화** — macOS에서 노트 내보내기
- 📦 **그룹 수집** — 대용량 문서를 나눠 요약
- 🗂️ **어떤 프로젝트/워크스페이스든** — `config.yaml`로 위키 루트 지정

## 사용 방법

| 입력 | Copilot 동작 |
|------|--------------|
| `convert report.pdf` | 바이너리 파일을 Markdown 캐시로 변환 |
| `ingest report` | 캐시/원본 Markdown에서 위키 페이지 생성 |
| `what does the wiki say about machine learning?` | 검색 후 답변 |
| `write a page about Python basics` | 새 페이지 생성 |
| `lint wiki` | 위키 품질 점검 |
| `sync from Apple Notes` | Apple Notes에서 내보내기 |

## 설치

### 사전 준비

- VS Code + GitHub Copilot Chat
- GitHub CLI ≥ 2.90 (`gh skill install`용)
- Python 3.8+ (첫 사용 시 `markitdown` 또는 `docling` 자동 설치)
- Apple Notes 수집은 macOS 전용

### 방법 1 — `gh skill install` (권장)

```bash
cd /path/to/your-project
gh skill install taikt/llm-wiki-skill llm-wiki
# 또는 디렉터리 지정
gh skill install taikt/llm-wiki-skill llm-wiki --dir .github/skills
```

업데이트:

```bash
gh skill update taikt/llm-wiki-skill llm-wiki
gh skill update taikt/llm-wiki-skill llm-wiki --dir .github/skills
```

### 방법 2 — 설치 스크립트 (gh CLI 불필요)

```bash
cd /path/to/your-project
bash <(curl -fsSL https://raw.githubusercontent.com/taikt/llm-wiki-skill/main/install.sh)
```

### 방법 3 — 저장소 클론

```bash
git clone git@github.com:taikt/llm-wiki-skill.git
# skills/llm-wiki를 프로젝트의 .github/skills/ 또는 .agents/에 복사
```

## 설정

`.github/skills/llm-wiki/config.yaml`을 열고 `root`를 위키 디렉터리로 설정합니다:

```yaml
venv: ~/code/venv          # 선택
converter: docling         # markitdown(빠름) | docling(스캔 PDF용)

projects:
  - name: default
    root: /path/to/your/wiki
    description: Your main wiki
```

## 프로젝트 구조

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

## 위키 폴더 구조

```
<root>/
├── raw/                  # 원본 문서(불변)
├── .llm-wiki/cached/     # 변환 캐시
└── wiki/                 # 위키 페이지(= Obsidian 보관함)
    ├── index.md
    └── log.md
```

## 기여하기

기여를 환영합니다! [CONTRIBUTING.md](../../CONTRIBUTING.md)를 참고하세요.

## 라이선스

[MIT 라이선스](../../LICENSE)로 배포됩니다.

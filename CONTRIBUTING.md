# Contributing to LLM Wiki — Agent Skill

Thanks for your interest in contributing! This guide covers how to set up the project, the conventions we follow, and how to submit a great pull request.

## Table of Contents

- [Code of Conduct](#code-of-conduct)
- [Getting Started](#getting-started)
- [Project Structure](#project-structure)
- [Development Workflow](#development-workflow)
- [Coding Conventions](#coding-conventions)
- [Commit Messages](#commit-messages)
- [Pull Request Process](#pull-request-process)
- [Reporting Bugs](#reporting-bugs)
- [Requesting Features](#requesting-features)

## Code of Conduct

Be respectful and constructive. Harassment, discriminatory language, or hostile behavior will not be tolerated. By participating, you agree to keep every discussion civil and focused on the project.

## Getting Started

1. **Fork** the repository and clone your fork:

   ```bash
   git clone git@github.com:<your-username>/llm-wiki-skill.git
   cd llm-wiki-skill
   ```

2. **Create a branch** for your change:

   ```bash
   git switch -c feat/short-description
   ```

3. **Try the skill locally** — copy `skills/llm-wiki` into a test project's `.github/skills/` (or `.agents/`) and point `config.yaml` at a scratch wiki directory with a `wiki/` subfolder.

4. **Verify your change** before opening a pull request (see [Development Workflow](#development-workflow)).

## Project Structure

| Path | Purpose |
|---|---|
| `skills/llm-wiki/SKILL.md` | Skill definition, argument parsing, workflows |
| `skills/llm-wiki/config.yaml` | Wiki projects and converter settings |
| `skills/llm-wiki/scripts/convert.py` | Document → Markdown cache conversion |
| `skills/llm-wiki/scripts/ingest_cached.py` | Ingest pages from the converted cache |
| `skills/llm-wiki/scripts/ingest_grouped.py` | Grouped ingest for large documents |
| `skills/llm-wiki/scripts/notes_export.py` | Apple Notes → Markdown export |
| `install.sh` | One-command installer |
| `docs/` | Localized READMEs and social preview |

## Development Workflow

- Keep changes small and focused; one logical change per pull request.
- Run the Python scripts you touched to confirm they still execute.
- Update `SKILL.md` when you change behavior or add a command.
- Update documentation (including the README) when setup or usage changes.

### Checks

```bash
# Syntax-check all scripts
python3 -m py_compile skills/llm-wiki/scripts/*.py

# Optional: verify the installer shell syntax
bash -n install.sh
```

## Coding Conventions

- **Scripts (Python):** follow PEP 8, keep them self-contained (standard library where possible), and avoid hard-coding absolute paths or machine-specific values.
- **SKILL.md:** keep instructions clear and deterministic; use imperative steps and explicit conditions.
- **config.yaml:** use portable example paths (e.g. `~/code/venv`, `/path/to/your/wiki`) — never commit personal or internal paths.
- Do not commit secrets, `.env` files, or generated caches.

## Commit Messages

Use [Conventional Commits](https://www.conventionalcommits.org/):

```
<type>(<scope>): <short summary>
```

Common types: `feat`, `fix`, `docs`, `refactor`, `test`, `chore`, `perf`.

Examples:

```
feat(ingest): support grouped ingest for large PDFs
fix(convert): handle files with spaces in the name
docs(readme): add multi-language links
```

## Pull Request Process

1. Make sure your branch is up to date with `main`.
2. Verify the syntax checks above pass.
3. Fill in the pull request template: what changed, why, and how it was tested.
4. Link related issues (e.g. `Closes #12`).
5. Be responsive to review feedback. Maintainers may request changes or ask questions.
6. A maintainer will merge once the PR is approved.

## Reporting Bugs

Open an issue with:

- A clear, descriptive title
- Steps to reproduce
- Expected vs. actual behavior
- Environment (OS, Python version, Copilot Chat / `gh` CLI version)
- Logs, stack traces, or screenshots when possible

Please search existing issues first to avoid duplicates.

## Requesting Features

Open an issue describing:

- The problem you're trying to solve
- Your proposed solution
- Any alternatives you considered

For larger changes, discuss the approach in an issue before writing code so we can align early.

---

Thanks for helping make LLM Wiki better!

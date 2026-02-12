# Copilot Instructions

This document provides guidance for AI assistants (GitHub Copilot, Claude, etc.) working in this workspace.

## Workspace Overview

This is a general-purpose development workspace for various projects and experiments. It's structured to support multiple development approaches while maintaining consistent conventions.

## Setup & Environment

### Initial Setup
```bash
# Clone repository
git clone <repo-url>
cd workspace

# For Node.js projects
npm install

# For Python projects
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

### Environment
- **Node**: v24.12.0 (via nvm)
- **npm**: 11.7.0
- **Python**: 3.9.6 (system)
- **Git**: 2.39.2
- **GitHub CLI**: 2.86.0 (~/bin/gh, authenticated)
- **No Homebrew**: Suggest alternatives or note manual installation required

## Directory Structure

```
workspace/
├── .github/
│   ├── copilot-instructions.md    # This file
│   ├── workflows/                 # GitHub Actions CI/CD
│   └── pull_request_template.md   # PR guidelines
├── docs/                          # Documentation (README, guides, architecture)
├── src/                           # Source code (organized by language/module)
├── tests/                         # Test files matching src/ structure
├── .gitignore                     # Version control exclusions
├── README.md                      # Project overview
├── package.json (Node) or
  pyproject.toml (Python)          # Dependency management
└── Configuration files            # .editorconfig, .eslintrc, etc.
```

## Code Conventions

### General
- **Type hints/declarations**: Use them where supported (TypeScript for JS, type hints for Python)
- **Naming**: camelCase (JS), snake_case (Python), PascalCase (classes/components)
- **Comments**: Only for "why", not "what" — code should be self-documenting
- **Imports**: Organize alphabetically, group by: external → internal → relative

### JavaScript/TypeScript
- Use `const`/`let`, avoid `var`
- Prefer modern ES6+ syntax (arrow functions, template literals, destructuring)
- Format with Prettier (if configured)
- Lint with ESLint (if configured)

### Python
- Follow PEP 8 conventions
- Type hints on function signatures (Python 3.9+)
- Use f-strings for formatting
- Virtual environment required (`venv/`)

## Build, Test, and Lint

### Build Commands
- **Node**: `npm run build` (if defined in package.json)
- **Python**: No build step typically required; use `pip install -e .` for development

### Test Commands
- **Run all tests**: `npm test` or `pytest`
- **Run single test**: 
  - Node: `npm test -- --testNamePattern="test name"`
  - Python: `pytest tests/test_file.py::test_function`
- **Watch mode**: `npm test -- --watch` or `pytest --watch` (with pytest-watch)

### Lint & Format
- **Lint**: `npm run lint` or `pylint src/`
- **Format**: `npm run format` or `black src/` (Python)
- **Type check**: `npm run type-check` or `mypy src/` (Python)

## Development Workflow

1. **Create a feature branch**: `git checkout -b feature/description`
2. **Make changes** in `src/` or `docs/`
3. **Test locally**: Run tests before committing
4. **Commit with clear messages**: `git commit -m "feat: description"` (follow conventional commits)
5. **Push and create PR**: GitHub Actions will run CI/CD checks

## Architecture & Key Patterns

### Project Organization (Multi-language)
- Keep language-specific code in separate directories (e.g., `src/js/`, `src/py/`)
- Shared utilities in `src/common/` or language-specific common modules
- Documentation in `docs/` applies to all modules

### Common Patterns
- **Async operations**: Use async/await (JS) or async context managers (Python)
- **Error handling**: Catch specific exceptions; log or propagate meaningfully
- **Configuration**: Environment variables via `.env` (never commit secrets)
- **Data validation**: Validate at entry points (CLI, API, etc.)

## Important Notes

- **No Homebrew**: Don't suggest `brew install` without noting manual installation required
- **GitHub CLI**: Located at `~/bin/gh` — may need `export PATH="$HOME/bin:$PATH"` in sessions
- **Virtual environments**: Always use `venv` for Python projects, not system Python
- **Secrets**: Never commit `.env` files, API keys, or credentials

## When in Doubt

- Check `README.md` for project-specific instructions
- Look at existing code for patterns and conventions
- Run tests before submitting changes
- If there are CI failures, check `.github/workflows/` for what's being tested

## Customization

This workspace is flexible. As you develop specific projects:
1. Create project-specific documentation in `docs/`
2. Add CI/CD workflows to `.github/workflows/`
3. Update this file to reflect actual conventions and tools used
4. Create a CLAUDE.md or .cursorrules for project-specific AI assistant guidance

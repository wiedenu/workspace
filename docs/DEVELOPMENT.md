# Development Guide

## Local Development Workflow

### 1. Environment Setup

```bash
# Clone the repo
git clone <repo-url>
cd workspace

# Install dependencies
npm install           # for Node projects
# OR
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt  # for Python projects
```

### 2. Running Code

```bash
# Start development server (if applicable)
npm run dev
# OR
python app.py

# Run in watch mode
npm run dev -- --watch
```

### 3. Testing

```bash
# Run all tests
npm test
# OR
pytest

# Run specific test file
npm test -- path/to/test.js
# OR
pytest tests/test_file.py

# Run with coverage
npm test -- --coverage
# OR
pytest --cov=src tests/
```

### 4. Code Quality

```bash
# Lint code
npm run lint
# OR
pylint src/

# Format code
npm run format
# OR
black src/

# Type checking (TypeScript or Python)
npm run type-check
# OR
mypy src/
```

### 5. Before Committing

1. Ensure all tests pass
2. Code is formatted and linted
3. Write clear commit messages (follow conventional commits)
4. Push to feature branch
5. Create pull request with description

## Debugging Tips

### JavaScript/Node
- Use `node --inspect` and Chrome DevTools
- Add `debugger;` statements
- Check browser console for frontend issues
- Use `console.log()` strategically (prefer structured logging)

### Python
- Use `pdb` for debugging: `import pdb; pdb.set_trace()`
- Or use `ipdb` for better experience: `from ipdb import set_trace; set_trace()`
- Check logs for error context
- Use `print()` for quick debugging (replace with logging later)

## Common Tasks

### Adding a Feature
1. Create feature branch: `git checkout -b feature/my-feature`
2. Write tests first (TDD approach recommended)
3. Implement feature to make tests pass
4. Ensure no regressions in other tests
5. Update documentation if needed
6. Commit and push

### Fixing a Bug
1. Create bug-fix branch: `git checkout -b fix/bug-description`
2. Write test that reproduces the bug
3. Fix code to make test pass
4. Verify the fix with manual testing
5. Ensure no new test failures
6. Commit with reference to issue if applicable

### Running a Single Test (Examples)

**Node/Jest:**
```bash
npm test -- --testNamePattern="specific test name"
npm test tests/unit/module.test.js
```

**Python/Pytest:**
```bash
pytest tests/test_module.py::test_function_name
pytest tests/test_module.py -k "test_name_pattern"
pytest tests/ -v  # verbose output
```

## Troubleshooting

| Problem | Solution |
|---------|----------|
| Dependencies won't install | Clear cache: `npm cache clean --force` or `rm -rf venv/` |
| Tests fail locally but pass in CI | Check Python/Node version match; clear build cache |
| Port already in use | `lsof -i :port-number` to find process; use different port |
| Git conflicts | Resolve in editor; run tests again before committing |
| Performance issues | Profile with built-in tools; check for N+1 queries/calls |

## Resources

- See `.github/copilot-instructions.md` for AI assistant guidance
- Check `docs/ARCHITECTURE.md` for design patterns
- Read `CONTRIBUTING.md` for contribution guidelines

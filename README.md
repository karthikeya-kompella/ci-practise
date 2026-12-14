# CI Practice — GitHub Actions

A small sandbox for learning **continuous integration** with GitHub Actions:
every push runs the test suite automatically, and a failing test turns the
build red.

---

## What's Inside

| File | Purpose |
|---|---|
| `calc.py` | A tiny function under test |
| `test_calc.py` | pytest tests for it |
| `.github/workflows/ci.yml` | Installs Python 3.12 + pytest and runs the tests on every push and pull request |
| `.github/workflows/hello.yml`, `main.yml` | First "hello world" workflows |

## How the CI Pipeline Works

```
git push ──► GitHub Actions starts an ubuntu-latest runner
               │
               ├── actions/checkout       get the code
               ├── actions/setup-python   install Python 3.12
               ├── pip install pytest
               └── pytest                 pass ✅ / fail ❌ shown on the commit
```

## Deliberately Broken Build

`add()` in `calc.py` currently returns `a - b`, so the tests **fail on
purpose**. This was used to see how a red build looks and how CI blocks a bad
change. Fixing it to `return a + b` turns the build green.

## Run Locally

```bash
pip install pytest
pytest -v
```

## What I Learned

- Workflow syntax: triggers (`on:`), jobs, runners and steps
- Reusing marketplace actions (`checkout`, `setup-python`)
- Why CI catches bugs before they reach the main branch

## Author

**Karthikeya Kompella** — [GitHub](https://github.com/karthikeya-kompella) ·
[LinkedIn](https://www.linkedin.com/in/karthikeyakompella/)

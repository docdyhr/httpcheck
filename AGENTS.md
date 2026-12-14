# AGENTS.md - httpcheck

Python CLI that checks HTTP status codes: the `httpcheck` package, plus the
legacy `httpcheck.py` script.

## Setup

```bash
python3 -m venv .venv && source .venv/bin/activate
pip install -e ".[dev]"   # ".[macos]" + `brew install terminal-notifier` for notifications
```

## Test, lint, smoke

```bash
pytest   # coverage gate (>=70%) comes from pyproject addopts
pylint --fail-under=10.0 $(git ls-files '*.py' | grep -v tests/ | grep -v -E '(httpcheck_menubar|macos_notifications|test_menubar)\.py$')
mypy httpcheck
pip-audit
python3 httpcheck.py --help
python3 httpcheck.py -f @examples/domains.txt   # live network, threaded path
```

## Hard boundaries

- Never break the existing CLI interface, including `python3 httpcheck.py`.
- Keep the transitive security floors in `pyproject.toml` (urllib3, certifi,
  idna, anyio, h11). CI's pip-audit resolves fresh and won't catch a dropped floor.
- `--async` is experimental: claim no speedup for it
  (`docs/development/ASYNC_BENCHMARK.md`).
- When a flag changes, update the `--help` copy in README.md.

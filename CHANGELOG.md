# Changelog

All notable changes to httpcheck will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Changed

- **Agent instructions live in `AGENTS.md`.** It keeps the setup, test, lint and smoke commands and the hard boundaries (29 lines). `CLAUDE.md` (was 271 lines) is now the single line `@AGENTS.md`. Version, coverage and dependency snapshots that kept drifting are gone, and `docs/release_process.md` no longer asks a release to update them.
- Removed unused internal code (dead-code sweep): 15 unused imports in five test modules, and three never-read assignments (`result` in `macos_notifications.py`'s osascript fallback, two in tests). No behaviour changes.

### CI

- **Dependabot auto-merge now calls the org workflow.** `.github/workflows/dependabot-auto-merge.yml` is a thin caller of `docdyhr/.github/.github/workflows/dependabot-auto-merge.yml` at `v1.1.0` (pinned by commit SHA) on `pull_request`. The old in-repo workflow ran on `pull_request_target`, which GitHub has blocked on public repositories since 2026-12-02, so it had stopped starting (last run 2026-12-01). Patch updates and minor updates of development dependencies get auto-merge once the required checks pass; majors get the `needs-human` label; anything else, and any `ruff` update, waits for review. It no longer approves the PR.

## [1.5.1] - 2026-10-22

### Security
- Runtime dependencies now set minimum versions for five packages that `requests` and `httpx` pull in: `urllib3>=2.8.0`, `certifi>=2026.10.19`, `idna>=3.15`, `anyio>=4.14.2` and `h11>=0.16.0`. A fresh install already got patched versions, but installing into an existing environment could keep vulnerable ones. Among the advisories this excludes: certifi's emSign root CAs with compromised intermediate keys (GHSA-6q48-6c7w-9gw2), AnyIO TLS host name encoding allowing certificate spoofing in `--async` mode (GHSA-82r6-8w77-94w6), h11 accepting malformed chunked bodies (GHSA-vqfr-h8mv-ghfj), and urllib3 forwarding sensitive headers across origins on redirects (GHSA-qccp-gfcp-xxvc).

### Changed
- Release docs: `docs/release_process.md` describes the release-PR flow and that pushing a version tag publishes to PyPI immediately; `docs/PYPI_PUBLICATION_GUIDE.md` no longer points at a non-existent `release.yml` or a token secret; the Sphinx changelog now covers 1.4.3 and 1.5.0.
- Development: the `dev` extras now pin `mypy==2.4.0` (was `1.20.2`, #55); `mypy httpcheck` passes unchanged in CI. Re-run `pip install -e ".[dev]"` to pick it up locally.

### Removed
- CI: the `claude-dependabot-merge.yml` and `claude-status-check.yml` callers. They said the cross-repo orchestrator in `docdyhr/.github` owned their schedule, but it never dispatched them. It checks this repo itself every week, and patch bumps still merge through `dependabot-auto-merge.yml`. The `ANTHROPIC_API_KEY` repo secret has no other user here and can be deleted.

## [1.5.0] - 2026-10-17

### Added
- **Configuration file support** (`~/.httpcheck.toml` and `./.httpcheck.toml`). User-defined defaults for timeout, retries, follow_redirects, output_format, verify_ssl, workers, retry_delay, max_redirects, and custom headers. Project-level config overrides user-level; CLI flags always take precedence.
- `load_config()` and `DEFAULT_CONFIG` are now part of the public API (`from httpcheck import load_config`).
- Conditional `tomli` dependency for Python 3.10 (Python 3.11+ uses the stdlib `tomllib`).
- Python 3.13 and 3.14 added to the CI test matrix and package classifiers.
- Experimental async mode via `--async` using httpx async client (mutually exclusive with `--fast`).
- Async checker module with protocol-restricted redirects and shared connection limits.
- `benchmarks/benchmark_async.py`: reproducible benchmark of `--async` against a baseline release on a local delay server. Results in `docs/development/ASYNC_BENCHMARK.md`: no speedup over `-f` at equal `--workers`.

### Fixed
- TLDManager keeps singleton semantics while allowing cache-dir overrides and sturdier cache/local/network fallback.
- CLI site processing honors explicit async/fast flags (guards against MagicMock truthiness in tests).
- Async performance benchmark wraps coroutine in `asyncio.run`, removing unawaited coroutine warnings.
- `--async` no longer crashes with `TypeError: AsyncClient.get() got an unexpected keyword argument 'max_redirects'` on every site when redirects are `always` or `never` (the default is `always`). `--max-redirects` is now applied to the async client, where httpx expects it.
- With `--follow-redirects http-only` or `https-only`, a retry no longer fails with `TypeError: … got multiple values for keyword argument 'allow_redirects'`. Each attempt wrapped the previous attempt's wrapper. In 1.4.3 the CLI reported the site as failed without retrying; on `main` the narrower exception handling made it crash.

### Changed
- CI runs `mypy httpcheck` in the lint job, which now installs the `dev` extras. The `dev` extras pin `mypy==1.20.2` and add `types-requests`, `types-tabulate`, `types-tqdm` and `tomli` (so mypy can check the Python 3.10 import path). mypy would have caught both of the crash fixes above.
- Typing fixes from mypy: a site with no parseable hostname now reports the input as its domain instead of `None`; `async_check_site` returns an `[unknown error]` status instead of `None` when `retries < 0`, matching `check_site`; the TLD cache save no longer fails when no update time is set.
- pre-commit: pyupgrade v3.16.0 → v3.22.0, because v3.16.0 crashes on Python 3.14 (`TypeError: cannot use a bytes pattern on a string-like object`) for any file starting with a comment, such as `httpcheck.py`. Its target is now `--py310-plus` to match `requires-python`, so annotations use `X | None` and `A | B` instead of `Optional`/`Union`.
- Docs now advertise `--async` and Read the Docs badge; roadmap/TODO reflect v1.4.3 release and v1.5.0 async focus.
- Roadmap: v1.5.0 now ships async I/O and configuration files (target October 2026); monitoring mode moves to v1.6.0 (target Q1 2027).
- README no longer claims a 2–3× speedup for `--async`; the benchmark found none.
- `--async` help text marks it experimental and not faster than `--fast`; `--workers` help now says it applies to both modes.

### Removed
- **Python 3.9 support**: `requires-python` is now `>=3.10` (Python 3.9 is end-of-life). pip on Python 3.9 will keep installing 1.4.3.

## [1.4.3] - 2026-03-09

### Fixed
- Bump version for republish to PyPI after environment policy update.
- Keep CI/CD pipeline current with manual dispatch support and scoped security scanning.

## [1.4.2] - 2026-01-08

### 🎉 Major Enhancement Release: Enterprise-Grade Improvements

This release transforms httpcheck into an enterprise-ready tool with comprehensive testing, professional documentation, structured logging, and performance monitoring.

### ✨ Added

#### Structured Logging System
- **New `httpcheck/logger.py` module** - Centralized logging configuration
- **Three new CLI flags**:
  - `--debug` - Enable debug logging with detailed execution flow
  - `--log-file FILE` - Write logs to file for monitoring and auditing
  - `--log-json` - Output logs in JSON format for ELK/Splunk integration
- **Multiple log levels**: DEBUG, INFO, WARNING, ERROR, CRITICAL
- **File logging support** - Write logs to disk for production monitoring
- **JSON logging format** - Machine-readable logs for aggregation systems
- **Quiet mode enhancement** - Now properly filters logs (ERROR+ only)

#### Comprehensive Testing
- **87 new CLI integration tests** - Complete coverage of CLI module
- **18 performance benchmark tests** - Baseline metrics for regression detection
- **3 performance threshold tests** - Automated performance gates for CI
- Test coverage increased from 73% to **88%**
- CLI module coverage increased from 22% to **94%**
- Total test count: 192 → **297 tests** (+105 tests, +55%)

#### Professional Documentation (Sphinx)
- **24 HTML documentation pages** with ReadTheDocs theme
- **Installation guide** - Multiple installation methods
- **Quick start tutorial** - Get started in 5 minutes
- **Complete usage guide** - Every CLI option documented with examples
- **15+ real-world examples**:
  - Basic health checks
  - Monitoring cron jobs
  - CI/CD integration (GitHub Actions, GitLab CI, Kubernetes)
  - Docker and Docker Compose deployments
  - Python API usage with code examples
  - Email alerting and database logging
- **Complete API reference** - Auto-generated from docstrings
- **Contributing guide** - Development setup and code standards
- **Search functionality** - Built-in documentation search

#### Performance Monitoring
- **pytest-benchmark integration** - Automated performance testing
- **Performance baselines established**:
  - URL validation: ~6μs (170,000 ops/sec)
  - Single site check: ~44μs (22,800 ops/sec)
  - File parsing: 85,700 URLs/sec
  - JSON output: 3,300 ops/sec
  - CSV output: 7,400 ops/sec
- **CI-ready threshold tests** - Fail build on performance regressions

### 🔧 Changed
- **Replaced all print() statements with structured logging** (13 → 0)
- **Enhanced error messages** with proper log levels
- **Improved CLI module organization** for better maintainability
- **Updated pyproject.toml** with pytest-benchmark dependency

### 📦 Package Improvements
- **Distribution packages built and validated**:
  - Source distribution: `httpcheck-1.4.2.tar.gz`
  - Wheel distribution: `httpcheck-1.4.2-py3-none-any.whl`
- **Ready for PyPI publication**
- **Documentation ready for ReadTheDocs hosting**

### 🎯 Quality Metrics
- **Test Coverage**: 88% (exceeds 70% target by 18%)
- **CLI Coverage**: 94% (exceeds 80% target by 14%)
- **Pylint Score**: 10.0/10 (maintained)
- **Security**: pip-audit clean (no vulnerabilities)
- **Total Tests**: 297 (from 192)
- **Documentation Pages**: 24 HTML pages

### 💡 Developer Experience
- **Complete API documentation** for library usage
- **Performance benchmarks** to prevent regressions
- **Contributing guide** with development workflow
- **Real-world examples** for common scenarios
- **CI-ready tests** for automated validation

### 🚀 Production Ready
This release makes httpcheck suitable for:
- **Enterprise monitoring** - Structured logging and alerting
- **DevOps automation** - CI/CD integration examples
- **Library usage** - Complete API documentation
- **Performance-critical applications** - Benchmarked and optimized

### 📝 Documentation
- Available at: `docs/_build/html/index.html`
- Ready for ReadTheDocs.io hosting
- Complete with search functionality
- Mobile-responsive design

---

## [1.4.1] - 2025-01-12

### 🔒 Security
- **CRITICAL**: Updated `requests` from 2.32.0 to 2.32.5 (fixes GHSA-9hjg-9r4m-mvj7)
- **CRITICAL**: Updated `urllib3` from 2.2.2 to 2.5.0 (fixes 2 security vulnerabilities)
- Updated `pip` to 25.3 (fixes GHSA-4xh5-x5gv-qwph)

### 🔧 Changed
- **Refactored main() entry point** - Moved from subprocess call to proper package function
  - Created new `httpcheck/cli.py` module with all CLI logic
  - Package now imports `main()` directly from `cli` module
  - Eliminates fragile subprocess dependency and improves performance
  - Maintains backward compatibility with existing `httpcheck.py` script
- **Improved package structure** - CLI logic now properly integrated into package

### ✨ Added
- **Type checking support** - Added mypy configuration to `pyproject.toml`
- **Pytest configuration** - Fixed asyncio deprecation warning with proper config

### 📦 Package Structure
- New `httpcheck/cli.py` - Complete CLI implementation (534 lines)
- Updated `httpcheck/__init__.py` - Now imports main from cli module
- Maintained `httpcheck.py` - Backward compatibility wrapper

## [1.4.0] - 2025-01-16

### 🎉 Major Release: Complete Architecture Modernization

This release transforms httpcheck from a monolithic script into a robust, modular Python package while maintaining 100% backward compatibility.

### ✨ Added
- **Complete modular architecture** - 8 specialized modules extracted from monolithic script
- **Comprehensive test suite** - 182 tests with 84% coverage
- **JSON and CSV output formats** - `--output json/csv` options
- **Custom HTTP headers** - `-H "Header: Value"` support (multiple allowed)
- **SSL verification control** - `--no-verify-ssl` option
- **Enhanced security validation** - Enterprise-grade input validation system
- **Package installation** - Proper Python package with `pip install -e .`

### 🔧 Changed
- **Architecture** - Reduced complexity from 1,151 lines to 807 lines across 8 modules
- **TLD caching** - Migrated from pickle to JSON for security
- **File processing** - Enhanced with size limits and injection protection
- **Error handling** - Improved error messages and retry logic

### 🔒 Security
- Fixed pickle deserialization vulnerability in TLD cache
- Added comprehensive input validation to prevent XSS and injection attacks
- Implemented DoS protection with file size and processing limits
- All dependencies audited with pip-audit (no vulnerabilities)

### 📦 Package Structure
- `httpcheck/__init__.py` - Package initialization and public API
- `httpcheck/common.py` - Shared utilities and constants
- `httpcheck/tld_manager.py` - TLD validation with JSON caching
- `httpcheck/file_handler.py` - File input with security validation
- `httpcheck/site_checker.py` - HTTP request handling and retry logic
- `httpcheck/output_formatter.py` - Multiple output formats
- `httpcheck/notification.py` - System notifications
- `httpcheck/validation.py` - Enhanced input validation & security

## [1.3.1] - 2024-06-27

### 🔒 Security
- **CRITICAL**: Replaced pickle with JSON for TLD cache serialization to eliminate security vulnerability
- Fixed potential code injection risk in cache deserialization

### ✨ Added
- Comprehensive unit test suite with pytest framework
- Basic test coverage for core functionality (URL validation, file parsing, TLD management)
- Modern `pyproject.toml` configuration with proper dependency management
- Separate optional dependency groups for macOS, development, and build tools

### 🔧 Changed
- **BREAKING**: TLD cache format changed from pickle (`.pickle`) to JSON (`.json`)
  - Existing pickle cache files will be automatically refreshed with JSON format
  - No user action required - migration is automatic
- Consolidated fragmented requirements files into clean dependency structure
- Improved error handling for JSON cache operations

### 🗑️ Removed
- Removed unused development dependencies from core requirements
- Eliminated redundant and outdated package versions
- Cleaned up duplicate and unnecessary imports

### 📦 Dependencies
**Runtime Dependencies (minimized):**
- `requests>=2.32.0` - HTTP client library
- `tabulate>=0.9.0` - Table formatting
- `tqdm>=4.67.0` - Progress bars

**Optional Dependencies:**
- `macos`: macOS menu bar app support (rumps, pyobjc-*)
- `dev`: Development tools (pytest, pylint, coverage)
- `build`: Build tools for macOS app (py2app)

### 🧪 Testing
- Added comprehensive test suite covering:
  - URL validation and normalization
  - File input parsing with comments
  - TLD cache management and JSON format
  - HTTP request mocking and error handling
  - Output formatting in different modes
- Configured pytest with coverage reporting (target >70%)

### 📚 Documentation
- Updated project documentation to reflect security improvements
- Added development workflow documentation
- Created comprehensive development plan for v1.4.0 refactoring
- Enhanced AI assistant guidance with current priorities

### 🏗️ Development
- Maintained pylint score of 10.0/10 throughout refactoring
- Established foundation for upcoming v1.4.0 modularization
- Improved code organization without breaking changes
- Enhanced error handling and user feedback

### 🔄 Migration Notes
- **TLD Cache**: Users with existing `.httpcheck/tld_cache.pickle` files will see automatic migration to `tld_cache.json` format on first run
- **Dependencies**: Users should update their installation:
  ```bash
  # For core functionality
  pip install httpcheck

  # For macOS menu bar app
  pip install httpcheck[macos]

  # For development
  pip install httpcheck[dev]
  ```

---

## [1.3.0] - 2025-04-29

### Added
- macOS menu bar application (onSite)
- Advanced redirect handling with multiple modes
- Comprehensive TLD validation with caching
- Threading support for parallel site checking
- File input with comment support
- Progress bars for multiple site checks
- Enhanced error handling and retry logic

### Changed
- Improved CLI argument structure
- Better output formatting options
- Enhanced notification system for macOS

---

## Previous Versions

See git history for changes in versions 1.0.0 through 1.2.x.

### Development Status

**Current**: v1.3.1 (Security and stability improvements)
**Next**: v1.4.0 (Major refactoring - modular architecture)
**Timeline**: See [ROADMAP.md](ROADMAP.md) for detailed development plan

For detailed development information, see:
- [DEVELOPMENT_PLAN.md](DEVELOPMENT_PLAN.md) - Executive overview
- [DEVELOPMENT.md](DEVELOPMENT.md) - Technical implementation guide
- [TODO.md](TODO.md) - Current task priorities
- [ROADMAP.md](ROADMAP.md) - Long-term vision

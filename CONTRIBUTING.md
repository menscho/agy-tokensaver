# Contributing to agy-tokensaver

Contributions, bug reports, live A/B results, and Gemini 4 cache telemetry reports are very welcome.

## Guiding Principles

1. **Zero runtime dependencies.** Everything under `mcp_app/`, `scripts/`, and `install.py` must run on **Python 3.9+ stdlib only** (no third-party packages, no Node.js, no Perl).
2. **Fail-open hooks.** A hook must never break a user's Antigravity session. Invalid, oversized, or unexpected inputs must pass through unchanged.
3. **Measured-first claims.** Keep documentation honest: separate live measurements, counterfactual replay estimates, and modelled estimates clearly (see [docs/perf.md](docs/perf.md)).
4. **Never rewrite shell commands.** Native `run_command` inputs and outputs stay untouched.

## Local Development & Verification

Run the full test and lint suite before opening a PR:

```bash
# Unit tests, fail-open checks, and hook regression suites
bash tests/run_all.sh

# Synthetic hook & tool output benchmark
python3 scripts/benchmark.py --demo

# Dev-only linters & type checks (optional: pip install ruff mypy coverage)
ruff check mcp_app scripts/*.py eval/*.py install.py tests/test_python_unit.py
mypy mcp_app scripts/*.py eval/*.py install.py tests/test_python_unit.py
```

## High-Value Ways to Help

- **Share Gemini 4 cache behavior telemetry** — Google has not published fixed prompt-cache TTLs. If you observe cache-hit/miss patterns on Neon, Carbon, Argon, Hydrogen, or Orchestrator, open a [Gemini 4 Cache Report](https://github.com/menscho/agy-tokensaver/issues/new?template=cache_report.md) or post in [Discussions](https://github.com/menscho/agy-tokensaver/discussions).
- **Run live A/B benchmarks** — See [eval/README.md](eval/README.md) to help measure the v1.6+ batched tools live.
- **Language outlines** — Improve symbol extraction in `mcp_app/fast_outline.py` with unit tests in `tests/test_python_unit.py`.
- **Cross-platform edge cases** — Windows path normalization, WSL, and macOS testing.

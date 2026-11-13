# Testing — structured gates

Run on exact head, record output in PR body:

- python3 scripts/verify-plugin-package.py --current-only
- python3 scripts/verify-plugin-package.py --require-no-bump origin/main
- python3 scripts/test-plugin-package.py
- python3 scripts/test-maintainer-policy.py
- python3 scripts/verify-docs-sync.py
- python3 scripts/test-verify-docs-sync.py
- muse plugins validate . --json (valid true, 1 warning)
- muse skills validate skills/diagram-design --json (valid True)

Benchmark harness: interleaved present/absent .muse-plugin, n>=30, median/p95/min/max. See [[Benchmarks]].

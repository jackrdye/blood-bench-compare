# `blood-bench-compare` — Agent & Contributor Guide

Pure-Blood multi-language benchmark runner and fail-closed regression gate (`caps: [.Fs, .Process, .Env, .Stdio]`, zero `.Net`, verified on Blood `0.0.28`).

## 1. Fast Orientation
```sh
blood map .                                  # Package symbols
blood show blood_bench_compare.ComparisonReport
```

## 2. File Map
- `main.blood` — CLI argument parser, exit codes, and orchestration entry point.
- `runner.blood` — Subprocess invocation of Blood/Rust/Python/shell benchmark targets and wall-clock timing capture.
- `parser.blood` — Output parsers for `blood bench` and external harness JSON/text lines.
- `stats.blood` — Median, percentile, MAD/IQR, and ratio calculations.
- `report.blood` — Regression gate (`evaluate_regressions`, `should_fail_regression_gate`), baseline JSON parser, and Markdown/JSON report renderers.
- `bench_compare_tests.blood` — Unit + seeded fuzz tests.
- `bench_tests.blood` — Self-benchmarks.

## 3. Hard Invariants
- **Capabilities:** Keep `package.blood` at `caps: [.Fs, .Process, .Env, .Stdio]` (zero `.Net`).
- **Fail-closed regression gate:** Missing baselines, unmatched workloads, or exceeded thresholds must never silently pass.
- **Pure renderers:** Keep `report.blood` formatters pure (`needs {}`) and directly unit-testable.
- **Lint clean:** `blood lint` (`{"lexicon": true}`) must report `0` findings.

## 4. Mandatory Verification Gate
```sh
blood check --all-errors && blood lint
blood test && blood test --release --engine native
blood test --release --guard=underflow && blood test --release --asan
blood test --fuzz 5s
blood-mutants --repo . --diff origin/main --fail-under 85
```

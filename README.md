<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="assets/banner-light.svg" />
    <img src="assets/banner-dark.svg" alt="blood-bench-compare — Single-binary pure-Blood cross-language benchmark runner & CI regression gate" width="100%" />
  </picture>
</div>

<p align="center">
  <strong>Single-binary pure-Blood cross-language benchmark runner &amp; CI regression gate.</strong>
</p>

<p align="center">
  <a href="https://github.com/anomalyco/blood"><img src="https://img.shields.io/badge/Blood-0.0.28-dc2626?style=flat-square" alt="Blood 0.0.28" /></a>
  <img src="https://img.shields.io/badge/caps-%5B.Fs%2C%20.Process%2C%20.Env%2C%20.Stdio%5D-30363d?style=flat-square" alt="caps: [.Fs, .Process, .Env, .Stdio]" />
  <a href="https://github.com/jackrdye/blood-mutants"><img src="https://img.shields.io/badge/mutants-92.06%25-238636?style=flat-square" alt="Mutation kill rate 92.06%" /></a>
  <a href="LICENSE-MIT"><img src="https://img.shields.io/badge/license-MIT%20%2F%20Apache--2.0-1f6feb?style=flat-square" alt="MIT OR Apache-2.0" /></a>
</p>

<p align="center">
  <a href="#worked-demo-cross-language-table--fail-closed-regression-gate">Demo</a> ·
  <a href="#build--install">Quickstart</a> ·
  <a href="#verification--performance-scorecard">Scorecard</a> ·
  <a href="#architecture--pure-core">Architecture</a> ·
  <a href="https://github.com/jackrdye?tab=repositories">All Blood Tools</a>
</p>

> [!WARNING]
> **Pre-alpha / unaudited.** Built on pre-alpha `anomalyco/blood` (`v0.0.28`). Not audited and not intended for production real-money funds — use synthetic data only.

## Worked Demo: Cross-Language Table + Fail-Closed Regression Gate

Run two benchmark binaries against a saved baseline and exit `1` automatically if any workload regresses past `+10.00%` (or disappears):

```sh
./blood-bench-compare \
  --cmd 'blood=blood bench --samples 10 --min-ms 150' \
  --cmd 'rust=./target/release/rust_bench' \
  --reference rust --runs 5 --markdown \
  --baseline bench-baseline.json --max-regression-pct 10
```

```markdown
| Workload | blood (median / p95) | rust (median / p95) | blood vs rust |
| :--- | ---: | ---: | ---: |
| `decode_order` | 340.0 ns / 340.0 ns | 240.0 ns / 240.0 ns | 1.42x |
| `wal_roundtrip_100` | 52.30 us / 52.30 us | 49.00 us / 49.00 us | 1.07x |

### Baseline Regression Check (threshold: +10.00%)

| Target | Workload | Baseline (median) | Current (median) | Delta | Verdict |
| :--- | :--- | ---: | ---: | ---: | :--- |
| blood | `decode_order` | 272.1 ns | 340.0 ns | +24.95% | regressed |
| blood | `wal_roundtrip_100` | 52.30 us | 52.30 us | 0.00% | pass |
| rust | `decode_order` | 240.0 ns | 240.0 ns | 0.00% | pass |
| rust | `wal_roundtrip_100` | 49.00 us | 49.00 us | 0.00% | pass |

### Methodology & Caveats

- **Sampling:** 3 measured run(s) per target after 0 warmup run(s); ratios computed from medians using exact integer arithmetic (tenths-of-nanosecond `ns_x10`, zero IEEE-754 floats).
- **Reference baseline:** `rust` (`1.00x`; lower ratios are faster, higher ratios are slower).
- **Caveats:** Cross-language timings are sensitive to CPU frequency scaling, harness overhead, and compiler flags; verify identical workloads and pin CPU conditions before publishing.
```

## Build & Install

Built and verified on **Blood `0.0.28`**:

```sh
git clone https://github.com/jackrdye/blood-bench-compare.git
cd blood-bench-compare
blood build blood_bench_compare.main --release -o blood-bench-compare
```

## CLI Quickstart

### 1. Ad-hoc cross-language comparison & baseline capture

Any benchmark harness can participate by printing `BENCH <workload> <value> <unit>` lines (or raw `blood bench` output):

```sh
./blood-bench-compare \
  --cmd 'blood=blood bench --samples 10 --min-ms 150' \
  --cmd 'rust=./target/release/rust_bench' \
  --reference rust \
  --runs 5 \
  --warmup 1 \
  --caveat 'Both binaries built with -O3; single-threaded on identical fixtures.' \
  --markdown \
  --save-baseline bench-baseline.json
```

### 2. Local CI regression gate against a saved baseline

```sh
./blood-bench-compare \
  --cmd 'blood=blood bench --samples 10 --min-ms 150' \
  --cmd 'rust=./target/release/rust_bench' \
  --reference rust \
  --runs 5 \
  --markdown \
  --baseline bench-baseline.json \
  --max-regression-pct 10
```

Exits `0` when all baseline workloads match and pass (or stay within overlapping IQR noise), and **fails closed** with exit `1` if any workload regresses beyond `+10.00%`, if any baseline `(target, workload)` is `missing` from the current run, or if zero baseline workloads match.

### 3. Declarative `bench.conf` suite file

```conf
# bench.conf
reference rust
runs 5
warmup 1
timeout 120
caveat Both targets compiled with -O3 on the same host.
target blood blood blood bench --samples 10 --min-ms 150
target rust lines ./target/release/rust_bench
```

```sh
./blood-bench-compare --config bench.conf --markdown --json report.json
```

> Star `blood-bench-compare` if you run reproducible cross-language benchmarks or local CI perf regression gates.

## Verification & Performance Scorecard

| Axis | Verified Status (`Blood 0.0.28 #43475fb3` check/lint/test/fuzz; baseline mutants/benches `0.0.26`, Apple M4 Max) |
| :--- | :--- |
| **Capability Isolation** | CLI: `[.Fs, .Process, .Env, .Stdio]` (zero `.Net`, zero `.Scheduler`; `.Env` is required by Blood `0.0.28` solely to read CLI arguments) · `stats.blood`, `parser.blood`, `report.blood`: **`needs {}`** |
| **Checks & Lint** | `blood check --all-errors` (`ok: check`) · `blood lint` with `{"lexicon": true}` (**`0` lint findings**) |
| **Test & Sanitizer Matrix** | 6/6 pass across VM (`--engine vm`), Native `-O3` (`--release --engine native`), `--release --guard=underflow`, and `--release --asan` |
| **Timed VM Fuzzing** | `blood test --fuzz 5s` — **0 failures** (**2,032** structured cases, **84** corpus entries, **1,597** edges) |
| **Mutation Testing ([`blood-mutants`](https://github.com/jackrdye/blood-mutants))** | **92.06% kill rate** (**394 / 428** killed, **0 unviable**, **0 timeouts**, 51.45s across 4 workers) |
| **Native `-O3` Benchmarks** | `bench_compute_stats_64`: **1.58 us** · `bench_parse_blood_bench_table`: **1.99 us** · `bench_render_markdown_report`: **877.4 ns** · `bench_json_baseline_roundtrip`: **2.31 us** (1.7–1.8 MiB RSS) |
| **Live Native CLI E2E** | Verified 574 KB `-O3` binary across `--version`, `--help`, 2-target `--cmd --markdown --save-baseline`, fail-closed `--baseline --max-regression-pct 10` (exit `0` pass, exit `1` on regression / missing baseline workload / empty baseline, exit `2` on corrupt baseline / malformed `BENCH` / workload dropout), and live `--config` driving `blood bench` |

## Architecture & Pure Core

- **`stats.blood` (`needs {}`, zero floats):** Exact 128-bit unsigned integer arithmetic (`U128`), `compute_stats` (`SampleStats { count, min_ns, p25_ns, median_ns, p75_ns, p95_ns, p99_ns, max_ns, iqr_ns, mean_ns }`), `ratio_x100` / `ratio_opt_x100`, `delta_bps`, `check_regression` (`Pass`, `Improved`, `Noise`, `Regressed`, `Missing`), `format_ns`, `format_ns_x10`, and `parse_pct_bps`.
- **`parser.blood` (`needs {}`):** Strict ANSI-safe parser for real Blood `0.0.28` `blood bench` tables (header detection anchored to leading `name` + `median`, requiring numeric `median` and `p95` columns in header-unit mode to reject diagnostic lines, plus inline-unit rows with commas and `ns`/`us`/`µs`/`ms`/`s`), strict `BENCH <workload> <value> <unit>` lines (failing immediately on malformed values or units), and declarative `bench.conf` files.
- **`report.blood` (`needs {}`):** Honest Markdown comparison & fail-closed regression table renderer (emitting explicit `missing` verdicts for any absent baseline `(target, workload)` and failing closed when zero baseline workloads match) with mandatory **Methodology & Caveats**, deterministic UTF-8 JSON serializer (`render_json`), and zero-dependency recursive-descent baseline JSON parser (`parse_baseline_json`) enforcing strict `SampleStats` distribution invariants (`Error.InvalidBaseline`).
- **`runner.blood` + `main.blood` (thin CLI):** Executes warmups and measured runs via `/bin/sh -c` with explicit `timeout_ns`, aggregates multi-run medians while requiring full workload consistency across every measured run, writes JSON/baseline files, and returns deterministic fail-closed CI exit codes.

## CLI Reference

| Flag | Default | Description |
| :--- | :--- | :--- |
| `--cmd SPEC` | *(none)* | Repeatable target command: `<label>=<command>` or `<label>:<blood\|lines\|auto>=<command>` |
| `--config PATH` | *(none)* | Load targets, `reference`, `runs`, `warmup`, `timeout`, and `caveat` directives from `PATH` |
| `--reference LABEL` | *(none)* | Target label used as the `1.00x` reference baseline column |
| `--runs N` | `3` | Measured runs per target (`>= 1`) |
| `--warmup W` | `0` | Discarded warmup runs per target before measuring |
| `--timeout SEC` | `120` | Per-invocation timeout in seconds (`1..=86400`) |
| `--markdown` | *(auto)* | Render Markdown comparison table and **Methodology & Caveats** |
| `--json PATH` | *(off)* | Write machine-readable JSON report to `PATH` (or `-` for stdout) |
| `--save-baseline PATH` | *(off)* | Save JSON report to `PATH` for future `--baseline` checks |
| `--baseline PATH` | *(off)* | Compare measured medians against saved JSON baseline at `PATH` |
| `--max-regression-pct PCT` | `10` | Maximum allowed regression percentage before exiting `1` (supports up to 2 decimal places, e.g. `7.5`) |
| `--no-iqr-noise` | *(off)* | Disable IQR-overlap noise suppression (`count >= 2` overlapping `[p25, p75]` ranges otherwise classify as `noise`) |
| `--caveat TEXT` | *(none)* | Repeatable explicit caveat appended to **Methodology & Caveats** |
| `--version` | — | Print version and exit |
| `-h`, `--help` | — | Print usage help and exit |

## Exit Codes

- `0` — Run succeeded and all baseline workloads matched without regressing past `--max-regression-pct`
- `1` — Fail-closed regression gate triggered: one or more workloads classified as `regressed` or `missing` against `--baseline`, or zero baseline workloads matched
- `2` — Invalid CLI flags, malformed config/baseline file (including impossible baseline `SampleStats` distributions), malformed `BENCH` line, multi-run workload dropout, I/O error, or benchmark command failure/timeout

## Local Verification

```sh
blood check --all-errors
blood lint
blood test --engine vm
blood test --release --engine native
blood test --release --guard=underflow
blood test --release --asan
blood test --fuzz 5s
blood bench --samples 10 --min-ms 150
```

## Contributing & Security

See [AGENTS.md](AGENTS.md) (for coding agents & fast repo orientation), [CONTRIBUTING.md](CONTRIBUTING.md), and [SECURITY.md](SECURITY.md).

## License

Dual-licensed under **`MIT OR Apache-2.0`** ([LICENSE-MIT](LICENSE-MIT) / [LICENSE-APACHE](LICENSE-APACHE)).

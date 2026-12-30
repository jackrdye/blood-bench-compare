# Contributing to `blood-bench-compare`

Contributions, bug reports, and new benchmark output parser formats are welcome.

## Design Principles

1. **100% pure Blood:** Keep `blood-bench-compare` a zero-dependency native Blood binary (`blood build --release`) with zero `.Net` capability and zero Python/runtime dependencies.
2. **Zero-`needs` statistical, parser, and reporting core:** `stats.blood`, `parser.blood`, and `report.blood` must require zero `needs {}` and zero IEEE-754 floats so every percentile, ratio, delta, and regression verdict is exact, deterministic, and fuzzable.
3. **Honest methodology by default:** Every generated comparison table must surface methodology details and explicit caveats.

## Local Verification

```sh
blood check --all-errors
blood lint
blood test
blood test --release --engine native
blood test --release --guard=underflow
blood test --release --asan
blood test --fuzz 5s
blood bench --samples 10 --min-ms 150
```

Contributions are dual-licensed under **`MIT OR Apache-2.0`**.

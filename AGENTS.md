# hw_blood_tracing

Standalone Blood workspace for decoding, analyzing, watching, exporting, and benchmarking Blood runtime and compiler traces (`.btr` snapshots and `.btrm` live shared-memory captures).

## Workflow

Work and commit directly on `main`.

```sh
blood check trace/ cli/
blood lint trace/ cli/
blood test trace/trace_tests.blood
blood test cli/cli_tests.blood
blood build --release blood_tracing_cli.main -o target/blood-trace
(cd bench && blood build --release --trace-instrument blood_tracing_bench.main -o ../target/tracing-bench)
```

## Invariants

- **Pure Blood, zero `unsafe`:** No `unsafe` blocks, no `.py`/`.sh` repo scripts, and no compiler-internal dependencies (`blood.drive*` or private `std.rt` layouts) inside `trace/` or `cli/`.
- **Strict wire safety:** Every decoder path in `trace/` must validate offsets, lengths, magic, versions, UTF-8, and counts before indexing; corrupt or truncated input must return a typed `TraceDecodeError` and never trap.
- **Wire parity with `hw_blood`:** Keep `trace/format.blood` and `docs/format-btr-v1.md` byte-exact with `std/rt/trace_ring.blood` in `MartinMikusat/blood`.
- **Visibility:** Mark every exported item and struct field `pub` and every internal helper or field `priv`.
- **Tests:** Every format rule, exporter, and CLI subcommand requires deterministic tests in `trace/trace_tests.blood` or `cli/cli_tests.blood`.

# hw_blood_tracing

Standalone pure-Blood tracing library, CLI tools, steady-state microbenchmarks, and binary format specifications for Blood's low-overhead runtime and compiler tracing captures (`.btr` snapshots and `.btrm` live shared-memory flight recorders).

> The compiler instrumentation pass (`--trace-instrument`), runtime ring buffer (`std.rt`), and public recording API (`std.perf.trace`) live in [`MartinMikusat/blood`](https://github.com/MartinMikusat/blood). This repository provides the standalone format specification, zero-`unsafe` `.btr`/`.btrm` decoder and analytics library, standalone `blood-trace` CLI, and steady-state overhead benchmarks.

## Workspace Layout

| Member | Package | Role |
|---|---|---|
| `trace/` | `blood_tracing` | Bounds-checked `BTR1` (`.btr`) and `BTRM` (`.btrm`) decoder, live double-read snapshotter, aggregation/percentiles, WWDC Hitch Time Ratio analysis, watchdog freeze attribution, compare diffs, and Perfetto / NDJSON / folded flamegraph exporters |
| `cli/` | `blood_tracing_cli` | Standalone `blood-trace` CLI (`inspect`, `watch`, `diff`, `export`) |
| `bench/` | `blood_tracing_bench` | Steady-state `ns/op` + zero-allocation hot-path microbenchmark covering manual spans, deadline spans, flows, compiler auto-hooks, and `.btrm` open+map latency |
| `docs/` | — | Normative [`BTR1`/`BTRM` v1 wire specification](docs/format-btr-v1.md), [architecture & research design](docs/design.md), and [roadmap](docs/TODO.md) |

## Quick Start

```sh
# Run the standalone library and CLI test suites
blood test trace/trace_tests.blood
blood test cli/cli_tests.blood

# Build the standalone trace inspector CLI
blood build --release blood_tracing_cli.main -o target/blood-trace

# Inspect a capture or export to Perfetto / NDJSON / folded stacks
target/blood-trace inspect capture.btr
target/blood-trace inspect capture.btr --json
target/blood-trace export capture.btr --perfetto out.perfetto.json --ndjson out.ndjson --folded out.folded

# Follow a live .btrm capture until its writer exits or crashes
target/blood-trace watch live.btrm --json

# Compare two captures (exits 2 on regression)
target/blood-trace diff base.btr candidate.btr

# Run the steady-state tracing microbenchmark (standalone package; requires Blood with --trace-instrument)
(cd bench && blood build --release --trace-instrument blood_tracing_bench.main -o ../target/tracing-bench)
target/tracing-bench
```

## Report and export behavior

- `--fn` matches names by substring. A watchdog freeze also matches its active function. An inferred overlap matches either endpoint.
- Filtered thread rows count matching records. Loss counters cover the whole thread or capture because the runtime cannot attribute lost records to individual functions.
- `--limit` caps the rows in each report section. Summary totals and regression checks include all matching records. Timeline and folded exports ignore this limit.
- Use a separate destination for each export. The CLI checks for conflicts with the input and other destinations before writing. Each file is replaced atomically.
- Folded stacks encode `%`, `;`, line feed, and carriage return as `%25`, `%3B`, `%0A`, and `%0D`. Perfetto timestamps and durations preserve fractional microseconds.

## Measured Overhead (Apple M4 ARM64)

| Path | Steady-State Cost | Hot-Path Heap Allocations |
|---|---:|---:|
| Disabled manual span | 0 ns/op | 0 |
| Compiler auto hook (OFF) | 1 ns/op | 0 |
| Compiler auto hook (suppressed) | 8–9 ns/op | 0 |
| Compiler auto hook (published `.btr` / `.btrm`) | 14–17 ns/op | 0 |
| Manual deadline span (pre-interned site) | 34 ns/op | 0 |
| `.btrm` 3 MiB preallocate + `mmap` open | 260–310 µs | — |

## Documentation

- [docs/format-btr-v1.md](docs/format-btr-v1.md) — Normative `BTR1` (`.btr`) and `BTRM` (`.btrm`) v1 binary format specification
- [docs/design.md](docs/design.md) — Compiler hooks, lock-free seqlock rings, WWDC hitch scoring, and async watchdog architecture
- [docs/TODO.md](docs/TODO.md) — Tracing roadmap and verification log

## License

MIT — see [LICENSE](LICENSE).

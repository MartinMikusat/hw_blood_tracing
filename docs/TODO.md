# Roadmap and Verification Summary

This page summarizes what is implemented and verified in Blood's tracing stack (runtime/compiler in [`MartinMikusat/blood`](https://github.com/MartinMikusat/blood), standalone decoder/tooling in this repository) and the tooling work that remains.

## Current Status

The v1 tracing stack is implemented and verified across macOS ARM64, Linux, and iOS simulator targets:

- **Wire format:** normative `BTR1` 96-byte snapshots and fixed-size `BTRM` live shared-memory captures, with strict bounds-checked decoding in pure Blood (zero `unsafe`).
- **Runtime:** per-thread manual (64 B) and auto (32 B) rings, lock-free seqlock publication, 128-byte cache-line isolation, capture-generation safety, fork handling, crash-safe `.btrm` mappings, and fast physical preallocation.
- **Compiler:** selective post-inlining `--trace-instrument` hooks with an inline relaxed atomic bit-0 guard, `preserve_mostcc` cold hooks, longest-acyclic-path selectivity, static-alloca hoisting, and a discardable `__blood_trace` catalog keyed by build ID.
- **Hitch analysis:** Apple WWDC dual-tier deadline detection, rolling 1-second Hitch Time Ratio with `good`/`warning`/`critical` severity, hitch-triggered snapshots with cooldown, and opt-in asynchronous heartbeat watchdog with debugger suppression and active-span attribution.
- **Display cadence:** macOS Metal per-window refresh periods, iOS ProMotion measured-step detection, and Linux Wayland output refresh propagation into wgpu frame deadlines.
- **Tooling:** standalone `blood-trace` CLI (`inspect`, `watch`, `diff`, `export`), live double-read `.btrm` watching, inclusive/self-time trees, explicit flows vs inferred overlaps, compare deltas, TTY/JSON, Perfetto, uniform-schema NDJSON, and exclusive-time folded stacks.

## Completed Milestones

| Area | Delivered |
|---|---|
| Format and decoder | `BTR1`/`BTRM` v1 wire specification; zero-`unsafe` decoder with bounds, count, UTF-8, and image-ID checks; typed decode errors; live double-read snapshot consistency; unknown-section skipping with bounded payloads |
| Runtime recorder | Dual per-thread rings; per-slot sequence protocol with release/acquire ordering; compact snapshot writer; `SIGKILL`-safe shared `.btrm`; atomic header flag publication; magic-last initialization; `F_PREALLOCATE` / `posix_fallocate` backing |
| Lifecycle and safety | Capture generations; thread registration pinning; deferred retirement; fork isolation; stale-handle guards for `Site`/`Span`/`Flow`; old-mapping pin for crash handlers; `TRACE_FLAG_DROPPED` for pre-present failures |
| Compiler instrumentation | Executable-only `--trace-instrument`; per-definition entry/exit hooks; inline bit-0 OFF guard (`adrp + ldr + tbz` on ARM64); `preserve_mostcc` cold hooks; longest-path selectivity (`160` straight-line / `80` looped); static-alloca hoisting for SROA/mem2reg; discardable relative-offset `__blood_trace` catalog; Mach-O `LC_UUID` and ELF GNU build ID extraction |
| Filtering and admission | `BLOOD_TRACE_MIN_US` duration threshold; `BLOOD_TRACE_CAT` exact/dot-prefix allowlist; `BLOOD_TRACE_MAX_RATE` per-thread one-second cap; suppressed/overwritten/incomplete/overflow/dropped-site accounting |
| Manual API and flows | Zero-cost-when-off manual spans, instants, intervals, counters, explicit flow markers; generation-checked C ABI; zero-cost-when-off `std.tasks` cross-thread causal flows |
| Hitch detection | Deadline spans with persisted resolved budget; Tier-1 warnings; Tier-2 criticals (default 100 ms); ten 100 ms buckets for rolling 1 s Hitch Time Ratio; 10 ms/s critical auto-dump threshold; 30 s cooldown; offline sliding-window severity |
| Watchdog | Opt-in heartbeat/pause/resume/poll API; macOS `P_TRACED` and Linux `TracerPid` debugger suppression; manual active-span stack (16) and auto shadow-stack (256) attribution; polling-thread freeze publication with `TRACE_WATCHDOG_AUTO_BIT` |
| UI telemetry | macOS Metal frame deadlines, per-window cadence, GPU queue delay, present lateness, occlusion gating, dropped frames, and Points-of-Interest/Dynamic Tracing signposts; iOS measured ProMotion cadence; Linux Wayland output refresh and balanced wgpu frame/flow paths |
| Offline tooling | `blood-trace` standalone CLI; live `.btrm` watch; per-site/category/thread rollups with percentiles; self-time trees; flow latency and overlap inference; hitch summary and watchdog freeze decoding; compare engine; Perfetto (`"bp":"e"` flows), NDJSON (`schema_version`-stable rows), and folded stacks |
| Upstream bridges | OTel span parenting, flow links, GPU queue delay, present lateness, dropped-frame attributes, and hitch/watchdog summaries; UTF-8-safe bounded log bridge |

## Measured Apple M4 ARM64 Results

### Steady-state microbenchmark

Uncontended release run; all hot-path operations perform zero heap allocations.

| Operation | Baseline | Final | Improvement |
|---|---:|---:|---|
| `manual_span_off` | 3 ns | 0 ns | Zero-cost OFF |
| `auto_hook_off` | 10 ns | 1 ns | 10× (`adrp + ldr + tbz`) |
| `auto_suppressed` (full atomic slot pinning) | 32 ns | 8 ns | 4.0× (4.0 ns/hook) |
| `auto_published` `.btr` / `.btrm` | 51 / 48 ns | 14 / 16 ns | 3.0–3.6× (7–8 ns/hook) |
| `manual_span` `.btr` / `.btrm` | 45 / 35 ns | 30 / 30 ns | 1.2–1.5× |
| `manual_deadline_site` / `flow_site_start_end` | — | 31 / 34 ns | Generation-safe pre-interned sites |
| `.btrm` open+map (3 MiB prealloc + mmap) | 4,235 µs | 260 µs | 16.3× |

### Clock measurements

| Clock source | Apple M4 cost | Note |
|---|---:|---|
| `clock_gettime_nsec_np(CLOCK_UPTIME_RAW)` | 9.16 ns/call (18.32 ns/pair) | Canonical capture/Metal/UI clock |
| Serialized `isb; mrs cntvct_el0` | 9.85 ns/call | Slower than `CLOCK_UPTIME_RAW` |
| `mach_absolute_time()` | 5.30 ns/call | Privacy Manifest restricted API |
| Unordered `mrs cntvct_el0` | 0.27 ns/call | Can reorder across measured instructions |

Apple M4 reports `CNTFRQ_EL0 = 1 GHz` and `mach_timebase = 125/3`. The design stores the measured clock domain/frequency and uses fixed-anchor conversion of both span endpoints rather than assuming a universal 24 MHz counter. The canonical clock remains `CLOCK_UPTIME_RAW`; the ARM64 auto fast path uses `cntvct_el0`/`cntfrq_el0` only for duration filtering and anchors published spans to the capture anchor.

### End-to-end workloads and self-traced compiler

| Workload | Baseline OFF / ON | Final OFF / ON | Binary size delta |
|---|---:|---:|---:|
| `bwc` (11-run median) | +5.0% / +13.8% | +0.4% / -2.4% `.btr` / +13.3% `.btrm` | +49 KB → +16 KB |
| `bsort` (11-run median) | +0.9% / +14.8% | -2.2% / -1.2%–+1.8% `.btr` | +49 KB → +16 KB |
| `bgrep` (10 threads, 11-run median) | +5.8% / +27.6% `.btr` / +50.0% `.btrm` | ~0% / ~0–4.2% `.btr` / +5.2% `.btrm` | +0.1 MB |
| Self-traced compiler (`lint std/rt/`, isolated warmed cache) | 17,112 functions; +3.0 MiB (+7.1%) | 6,451 functions (-62.3%); ~0% OFF; +2.9% vs OFF (45.1M calls, 0 overwritten/incomplete/overflow/dropped sites) | +1.16 MiB (+2.74%) |

### Verification summary

- Deterministic runtime tests cover ring-wrap stress, multi-thread contention, thread-slot recycling, fork behavior, crash/trap snapshots, `SIGKILL` `.btrm` survival, zero-allocation hot paths, generation-safe site/flow handles, and watchdog nested-span attribution.
- Decoder and CLI tests cover every format rule, corrupt/truncated inputs, count overflows, invalid UTF-8, image-ID mismatch, live double-read retries, Perfetto/NDJSON/folded exports, compare deltas, and live `watch` behavior.
- UI/display tests cover macOS `CADisplayLink` target-timestamp handling, mixed-refresh per-window budgets, iOS measured ProMotion cadence, Linux Wayland millihertz conversion/clamping, and balanced frame/flow close paths.
- The full self-traced compiler run records 45.1M calls with zero overwritten, incomplete, shadow-overflow, or dropped-site losses.

## Future Tooling Ideas

| Idea | Why it helps | Rough shape |
|---|---|---|
| **Dedicated native GUI trace viewer in Blood** | Timeline inspection is currently split across TTY, JSON, Perfetto, and folded exports; a native viewer can make hitches, flows, and self-time immediately navigable without external tools | Blood-native desktop app using the existing UI layer: multi-thread timeline, zoom/pan, flow arrows, hitch heatmap, loss badges, search/filter by site/category/thread, live `.btrm` attach, side-by-side compare |
| **Live flamegraph TUI** | Folded stacks are post-processed offline; interactive terminal exploration fits CLI/SSH workflows | Streaming folded-stack renderer with incremental `.btrm` updates, top self/inclusive views, depth cutoff, regex/category filter, diff highlighting between captures |
| **Cross-process trace merging** | Multi-process apps and service trees currently produce independent captures; root-cause analysis needs aligned causal timelines | Merge multiple `.btr`/`.btrm` captures using PID/process metadata, per-process clock anchors, and shared flow IDs; emit a merged `BTR1`-compatible analysis view and unified Perfetto/NDJSON exports |
| **Windows ETW/DXGI cadence parity** | Windows currently has clock-domain/format constants but lacks the same deadline and live-cadence story as macOS Metal and Linux Wayland | ETW provider/consumer integration for runtime events, DXGI swap-chain/frame-statistics cadence feeding `blood_trace_set_refresh_period_ns`, deadline frame spans, and debugger/ETW-aware watchdog suppression |
| **Symbolication from build IDs** | Catalog names/files are embedded, but stripped production captures may need external symbol lookup | Resolve `image_id` against dSYM/PDB/ELF symbol files while preserving the same `fn_rel` catalog keying and alias merging |
| **Live streaming/rotation for long runs** | `.btrm` is a fixed 3 MiB window; long-running services may want continuous retention | Optional ring-of-captures or bounded streaming exporter that preserves the same slot protocol and crash safety |

### Explicitly deferred from v1

- `@trace(never | always)` source attributes (compiler-side selectivity and env filters cover v1 without changing the BIR/wire contract).
- `MTL4CounterHeap` per-pass GPU counters and `MXHangDiagnostic` MetricKit pairing.
- Background continuous streaming daemon/compression.
- Per-window `runner` draw-span deadlines on mixed-refresh displays (frame spans already use the active window's refresh cadence; extending the shared `WindowHost` C ABI would be a separate UI-contract change).
- Guaranteed synchronous fatal `write(2)` dumps (pre-mapped shared `.btrm` is the crash-safe path).

## Public References

- [`MartinMikusat/blood`](https://github.com/MartinMikusat/blood) — compiler, runtime, recording API, and bridges
- Apple Developer Documentation: [Understanding hitches in your app](https://developer.apple.com/documentation/quartzcore/understanding-hitches-in-your-app) and WWDC render-loop guidance
- LLVM XRay — <https://llvm.org/docs/XRay.html>
- NanoLog — <https://github.com/PlatformLab/NanoLog>
- Perfetto — <https://perfetto.dev/docs/reference/trace-packet-proto>
- Go execution tracer / FlightRecorder — <https://go.dev/blog/execution-traces-2024>

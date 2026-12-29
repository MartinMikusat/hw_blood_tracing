# Architecture and Research Design

This document describes the design of Blood's low-overhead runtime and compiler tracing system and the standalone `hw_blood_tracing` decoder/tooling. The compiler instrumentation pass, runtime ring buffer, and recording API live in [`MartinMikusat/blood`](https://github.com/MartinMikusat/blood); this repository provides the normative wire specification, zero-`unsafe` decoder, analytics, exporters, CLI, and steady-state benchmarks.

The design combines selective compiler instrumentation with a bounded, allocation-free per-thread flight recorder. Captures are either self-contained `BTR1` snapshots (`.btr`) or fixed-size live shared-memory files (`BTRM`, `.btrm`) that remain readable after `SIGKILL`. All analysis is offline or read-only over captured bytes.

## 1. System Overview

```text
LLVM post-inlining hooks ──► per-thread auto ring (32 B slots) ──┐
Manual spans / flows     ──► per-thread manual ring (64 B slots) ┼─► BTR1 snapshot (.btr)
Metal / Wayland / C ABI  ──► manual ring + deadline spans         │   or BTRM live mmap (.btrm)
                                                                  ▼
                                   blood_tracing decoder ──► TTY / JSON / Perfetto / NDJSON / folded
```

Key invariants:

- **Zero-cost when disabled:** disabled compiler hooks execute a single relaxed atomic load and branch; manual spans short-circuit on the same off-state tag.
- **Bounded memory, no hot-path allocation:** fixed-size rings and fixed-width records; every recorded operation in the steady-state benchmark performs zero heap allocations.
- **Single writer per ring:** each thread owns its rings; readers never coordinate with the writer through a shared head pointer.
- **Capture-generation safety:** every capture gets a unique generation (`pid << 32 | capture_sequence`), and site/flow handles are checked against it so stale handles cannot leak records into a later capture.
- **Strict decode safety:** untrusted captures are decoded with checked bounds, count limits, UTF-8 validation, and image-ID verification; malformed input returns a typed error and never traps.

## 2. Compiler Post-Inlining Instrumentation

### 2.1 Hook insertion and calling convention

`--trace-instrument` instruments eligible function definitions after inlining/specialization decisions, at the LLVM IR body boundary. Rather than applying module-wide `instrument-function-*` attributes, the compiler inserts explicit entry/exit hooks into each selected function body:

- An **inline relaxed atomic bit-0 guard** loads `ROOT_TRACE_STATE` with monotonic ordering and tests bit 0. Every off state has bit 0 set (`1`, `g | 1`, `g | 3`); an active mapping is page-aligned and even. On ARM64 this lowers to `adrp + ldr + tbz` with no register spills, giving a measured 1 ns disabled hook cost. Exit guards are inserted before each `ret`.
- The cold slow-path hooks are hidden, `cold noinline` functions declared with `preserve_mostcc`:
  - `__blood_trace_enter(ptr fn, ptr descriptor)`
  - `__blood_trace_exit(ptr fn)`
- The guard branch carries cold branch weights so the hot path remains fall-through.
- Static entry-block `alloca`s are hoisted above the guard and the guard splits the entry block into a pre-guard and `__tr_body` block. This preserves LLVM SROA and `mem2reg` instead of turning static allocas into dynamic ones.
- The descriptor argument is kept live under full LTO with an `asm sideeffect` reference, while the hook declarations themselves are rooted with `@llvm.used` so LTO does not remove the runtime contract.

### 2.2 Selectivity heuristics

Instrumentation is deliberately selective. Functions are excluded when they are signal-safe, cold, non-ordinary fork roles, `always_inline`/`inline_hint`, runtime/trace/crypto/hash/redacted symbols, or compiler/runtime helpers. Targets must be Mach-O or ELF.

For remaining functions, eligibility uses a longest-acyclic-path weight over reachable blocks (not a sum of all mutually exclusive switch arms) and a reachable-loop verdict:

- straight-line or wide-dispatcher weight `>= 160` instructions, or
- weight `>= 80` with a reachable loop, or an explicit `@inline(never)` loop.

This approximates XRay's roughly 200-instruction baseline while avoiding pathological instrumentation of small scanner/hash-probe loops. On a self-traced compiler build it reduced instrumented functions from 17,112 to 6,451 (-62.3%) while preserving hot-path visibility.

Runtime admission adds a second filter: auto spans shorter than `BLOOD_TRACE_MIN_US` (default 100 µs; `0` records all) are counted as suppressed. Optional `BLOOD_TRACE_CAT` category allowlists and `BLOOD_TRACE_MAX_RATE` per-thread one-second admission caps bound retained auto traffic without evicting manual frame/GPU evidence.

### 2.3 Discardable `__blood_trace` catalog

Each eligible definition emits a 16-byte descriptor in a dedicated section:

```text
{ fn_rel: i32, name_rel: i32, file_rel: i32, line: u32 }
```

Offsets are relative to the descriptor record itself. On Mach-O the section is `__DATA,__blood_trace`; on ELF it is `blood_trace` with COMDAT so linker garbage collection can discard dead records. Descriptors are rooted only by their owning definition, not by a dense pre-assigned function ID, so object caches and incremental builds stay independent.

At startup the runtime registers the section range and the lowest descriptor function as `text_load_addr`, extracts the 16-byte build ID (Mach-O `LC_UUID` or ELF `NT_GNU_BUILD_ID`), and publishes the catalog for `SEC_AUTO_CATALOG` / the live catalog region. Auto records store a 32-bit `fn_rel`; the decoder resolves it against the catalog and merges aliases/identical-code-folded functions that share one `fn_rel`. On ARM64, catalog registration also samples `cntfrq_el0` and `cntvct_el0` once to anchor the hardware counter to the monotonic clock.

The catalog is discardable from the binary when a function is removed, and the 16-byte image ID prevents records from one build being decoded against another build's catalog.

## 3. Runtime Data Plane

### 3.1 Per-thread rings and capture modes

Each registered thread has two fixed-width rings:

| Ring | Record size | Private snapshot capacity | Live `.btrm` capacity |
|---|---:|---:|---:|
| Manual | 64 bytes | 4,096 slots (256 KiB) | 1,024 slots (64 KiB) |
| Auto | 32 bytes | 8,192 slots (256 KiB) | 2,048 slots (64 KiB) |

Private snapshot mode supports up to 256 threads; the live shared file reserves 16 thread slots. `trace_route` points the thread's recording cursors at either its private rings or its shared `.btrm` slot before the slot goes live, so the recording path never branches on capture mode.

`.btrm` captures are 3 MiB fixed-size files, fully backed before mapping so a full disk cannot raise `SIGBUS` on first write. Darwin uses `F_PREALLOCATE` + `ftruncate`; Linux uses `posix_fallocate`; a 16 KiB zero-write fallback remains for filesystems that do not support preallocation. This replaced an earlier 768-syscall startup zero-write path and cut `.btrm` open+map time from 4,235 µs to 260 µs on Apple M4.

### 3.2 Lock-free SPSC/seqlock rings

Each ring is single-producer (the owning thread), multi-reader (snapshot or live decoder). There is no shared head cursor. A record slot is published with a per-slot sequence word:

1. Writer stores `slot[0] = 0` with release ordering.
2. Writer stores all payload words with release ordering.
3. Writer stores `slot[0] = seq` with release ordering.
4. Writer stores the ring high-water `hw = seq` with release ordering.

Slot index is `(seq - 1) & (capacity - 1)`, with power-of-two capacities. Sequence `0` means "being written/unpublished"; the high-water is a monotonic count, not a wrapped index.

On ARM64 the payload and sequence release stores lower to release stores/loads without an explicit `dmb ish`; a reader that observes any new payload word with acquire ordering is synchronized with the release sequence and can safely recheck the sequence word last. A reader accepts a slot only if the sequence recheck still equals the expected value; otherwise it classifies the record as overwritten (producer advanced) or incomplete/torn. The `BTR1` snapshot writer copies retained slots into compact scratch under the runtime registry lock; the live `BTRM` reader uses the full-file double-read protocol described in the format specification.

### 3.3 Cache-line isolation

On Apple Silicon the cache line is 128 bytes. The runtime groups read-mostly hot words (`TG_HOT`: minimum threshold, off flag, image/catalog bases, capture generation, live mapping base) at a 128-byte-aligned offset and keeps write-hot counters, locks, hitch state, and per-thread hot data on separate lines. This prevents frequent counter/lock writes from invalidating the cache lines that every recording fast path reads.

Per-thread state also caches the threshold in tick units, tick frequency, ring pointers, and the active shadow stack in TLS; the fast path avoids shared loads beyond the guard, registration pin, and slot publication.

### 3.4 Lifecycle, fork, and crash behavior

- Thread slots are registered with a generation-tagged pin word (`TT_REG_GEN`), allowing teardown to wait for in-flight writers without blocking the hot path.
- Forked children drop inherited TLS/runtime state and do not write to the parent's shared mapping.
- Live capture installation is serialized across cooperating starters with a parent-directory lock and atomic hardlink/rename; if another live process owns the requested `.btrm` name, the new writer redirects to `<stem>.<pid>.btrm` instead of unlinking the live file.
- A `TG_LIVE_PIN` reference keeps the previous mapping reachable for one session while crash handlers or in-flight writers may still touch it.
- Crash handlers set the `CRASH` header flag (`TRACE_HEADER_FLAG_CRASH`) and mirror loss counters; the shared mapping means published records survive `SIGKILL` without a flush.
- `BLOOD_TRACE_OUT` selects the capture path; a `.btrm` suffix selects live shared mode, otherwise snapshots use `.btr`.

## 4. Apple WWDC Dual-Tier Hitch Detection and Rolling Hitch Time Ratio

Deadline-aware spans carry `TRACE_FLAG_DEADLINE` and a deadline period in `arg_meta` (defaulting to the active display refresh period). When a span completes past its deadline, the runtime sets `TRACE_FLAG_HITCH` and records excess time `elapsed - deadline`.

Hitch handling follows Apple's dual-tier render-loop model:

- **Tier 1 warning:** every missed deadline increments the warning count and contributes excess time.
- **Tier 2 critical:** a single hitch at or above the critical threshold (default 100 ms, configurable with `BLOOD_TRACE_HITCH_MS`; `0` disables snapshot triggers) increments the critical count and can trigger a snapshot.
- **Rolling 1-second Hitch Time Ratio:** excess time is accumulated in ten 100 ms buckets covering a sliding 1-second window. When the rolling ratio reaches the critical ratio threshold (default 10 ms/s), a hitch snapshot is requested, subject to a 30-second cooldown. A try-lock guards bucket updates; an unlocked reader rechecks the bucket epoch before pairing a tag with its excess value.

Offline analysis independently reconstructs a sliding 1-second window over all hitch records, using a half-open `>= 1s` expiry boundary, and reports:

| Metric | Meaning |
|---|---|
| `warnings` | All hitch records (including watchdog freezes) |
| `criticals` | Records with duration `>= 100 ms` (and watchdog freezes) |
| `total_excess_ns` | Sum of excess past deadline (or `stall_ns` for freezes) |
| `peak_ratio_ns_per_s` | Maximum excess in any sliding 1-second window |
| `severity` | `good` (< 5 ms/s), `warning` (5–<10 ms/s), `critical` (>= 10 ms/s) |

Watchdog freeze records (`dur_ns = 0`, positive `arg0`) are always counted as critical stalls and add `arg0` as excess. Snapshot headers carry `TRACE_HEADER_FLAG_HITCH` for hitch-triggered captures and `TRACE_HEADER_FLAG_CRASH` for crash-triggered captures.

## 5. Opt-In Asynchronous Heartbeat Watchdog

The main-thread watchdog is opt-in and designed to diagnose active freezes, including stalls while the main thread is blocked in a kernel wait or long native call.

- The application starts it with `Watchdog.start(threshold_ns)` and stops it with `Watchdog.stop()`; the runtime exposes heartbeat, pause, and resume entry points. Event loops pause/resume around idle waits so normal sleep is not reported as a freeze.
- The watched thread publishes a heartbeat timestamp and keeps a lightweight active-span view: a 16-entry manual active-span stack guarded by a seqlock and a 256-frame auto shadow stack. The sampler reads the top manual span first, falling back to the top auto frame.
- A polling thread observes `now - heartbeat >= threshold` and, if enabled, suppresses reports while a debugger is attached:
  - macOS: `sysctl` process info, checking `P_TRACED`;
  - Linux: `/proc/self/status`, checking for a non-zero `TracerPid`.
  - Query failures are treated as detached so a failed inspection cannot permanently silence the watchdog.
- When a freeze is claimed, the polling thread publishes the `watchdog.freeze` instant record on its own thread so the watched thread can remain blocked. `arg0` carries `stall_ns`, `arg1` encodes the active manual site ID or auto `fn_rel` with `TRACE_WATCHDOG_AUTO_BIT` (bit 63), and `arg_meta` carries the active span's in-flight duration.
- The runtime takes a bounded registry lock while sampling the watched slot, validates the watched registration before and after sampling, and uses a cooldown to prevent freeze storms.

The freeze record is intentionally an ordinary manual record with `TRACE_FLAG_HITCH`, so offline tools decode it with the same record path as other events while providing dedicated `watchdog_freezes` output, TTY/JSON/NDJSON attribution, and Perfetto metadata.

## 6. Display Cadence Parity: macOS/iOS Metal and Linux Wayland

Frame deadlines are only meaningful when the refresh period matches the display actually presenting the window. The runtime clamps refresh periods to `[1 ms, 100 ms]` and defaults to 60 Hz (`16,666,667 ns`) when no display cadence is known.

### macOS Metal

- The shell reads `NSScreen.maximumFramesPerSecond` and a guarded `CADisplayLink.duration` and pushes the cadence through `blood_trace_set_refresh_period_ns` and `ui_metal_set_refresh_period_ns`.
- `UiMetal` stores a per-window refresh period so a 120 Hz window and a 60 Hz external window do not clobber each other's deadlines through the process-wide value.
- Frame spans are deadline-tagged with the resolved period in `arg_meta`; frame flows use `FLOW_START`/`FLOW_STEP`/`FLOW_END` and mark dropped frames with `TRACE_FLAG_DROPPED`.
- Metal telemetry includes `GPUStartTime`/`kernelEndTime` queue delay on async intervals, `targetTimestamp`/`presentedTime` presentation lateness on flow ends, and window-occlusion gating so occluded windows do not report false hitches.
- Optional signposts use Points of Interest for hitches, late presents, and dropped frames, with Dynamic Tracing signposts for general intervals.

### iOS ProMotion

A ProMotion `CADisplayLink` can tick at 60 Hz even when the panel's maximum is 120 Hz (for example in Low Power Mode or without the minimum-frame-duration key). iOS therefore prefers the measured step `targetTimestamp - timestamp` when it is finite and within `(1 ms, 100 ms)`, falling back to `CADisplayLink.duration`, then `UIScreen.maximumFramesPerSecond`, all clamped to the runtime range. This keeps a genuine 120 Hz deadline at 8.33 ms while reporting 16.67 ms for a 60 Hz link.

### Linux Wayland / wgpu

- Wayland `wl_output.mode` reports refresh in millihertz. The Linux shell converts it to nanoseconds (`1e12 / mHz`), follows the fastest refresh among shown outputs (or the active output when none are marked shown), and resets to 60 Hz when the reported refresh is unknown/zero.
- The cadence is pushed into both the wgpu renderer (`ui_wgpu_set_refresh_period_ns`) and the runtime (`blood_trace_set_refresh_period_ns`), so `ui.gpu.frame` deadline spans use the same budget semantics as macOS Metal.
- Frame begin/end and flow close paths are balanced across all exits, including pre-acquire failures (reported as dropped instants) and post-start dropped frames.

## 7. Clocks and Apple M4 Measurements

### 7.1 Clock sources

Apple M4 measurements (`CNTFRQ_EL0 = 1 GHz`, `mach_timebase = 125/3`):

| Clock source | Measured cost | Notes |
|---|---:|---|
| `clock_gettime_nsec_np(CLOCK_UPTIME_RAW)` | 9.16 ns/call (18.32 ns/pair) | Canonical capture/Metal/UI clock |
| `isb; mrs cntvct_el0` (serialized) | 9.85 ns/call | Slower than `CLOCK_UPTIME_RAW` |
| `mach_absolute_time()` | 5.30 ns/call | Apple Privacy Manifest restricted API |
| `mrs cntvct_el0` (unordered) | 0.27 ns/call | Can reorder across measured instructions |

Design decision: `CLOCK_UPTIME_RAW` is the canonical clock for headers, manual spans, Metal/UI timestamps, and published auto-span endpoints, giving exact parity with `CACurrentMediaTime` and Metal `GPUStartTime`. On ARM64, the auto-span fast path reads `cntvct_el0`/`cntfrq_el0` for duration filtering and anchors published start/end values to the capture's `CLOCK_UPTIME_RAW` anchor. The runtime stores the measured clock domain and frequency instead of assuming a universal 24 MHz tick; this handles both 24 MHz M1–M3 counters and the 1 GHz M4 counter. Fixed-anchor conversion of both endpoints guarantees parent/child timestamp monotonicity even under OS jitter or fractional-tick rounding.

### 7.2 Steady-state overhead (Apple M4 ARM64, release, zero hot-path allocations)

| Operation | Baseline | Final | Improvement |
|---|---:|---:|---|
| `manual_span_off` | 3 ns | 0 ns | Zero-cost OFF |
| `auto_hook_off` | 10 ns | 1 ns | 10× (`adrp + ldr + tbz`) |
| `auto_suppressed` (full atomic pinning) | 32 ns | 8 ns | 4.0× (4.0 ns/hook) |
| `auto_published` `.btr` / `.btrm` | 51 / 48 ns | 14 / 16 ns | 3.0–3.6× (7–8 ns/hook) |
| `manual_span` `.btr` / `.btrm` | 45 / 35 ns | 30 / 30 ns | 1.2–1.5× |
| `manual_deadline_site` / `flow_site_start_end` | — | 31 / 34 ns | Generation-safe `Site` |
| `.btrm` open+map (3 MiB prealloc + mmap) | 4,235 µs | 260 µs | 16.3× |

### 7.3 End-to-end workloads and self-traced compiler (Apple M4)

| Workload | Baseline OFF / ON | Final OFF / ON | Binary size delta |
|---|---:|---:|---:|
| `bwc` (11-run median) | +5.0% / +13.8% | +0.4% / -2.4% `.btr` / +13.3% `.btrm` | +49 KB → +16 KB |
| `bsort` (11-run median) | +0.9% / +14.8% | -2.2% / -1.2%–+1.8% `.btr` | +49 KB → +16 KB |
| `bgrep` (10 threads, 11-run median) | +5.8% / +27.6% `.btr` / +50.0% `.btrm` | ~0% / ~0–4.2% `.btr` / +5.2% `.btrm` | +0.1 MB |
| Self-traced compiler (`lint std/rt/`, isolated warmed cache) | 17,112 functions; +3.0 MiB (+7.1%) | 6,451 functions (-62.3%); ~0% OFF; +2.9% vs OFF with 45.1M calls, 0 overwritten/incomplete/overflow/dropped sites | +1.16 MiB (+2.74%) |

These figures are workload- and machine-dependent; the benchmark harness in this repository is the reproducible source of steady-state numbers.

## 8. Decoding, Analytics, and Exports

The standalone `blood_tracing` package decodes both formats with strict bounds, UTF-8, count, and image-ID validation. Live `.btrm` reading uses the double-read snapshot protocol; the CLI retries a fresh pair if a writer replaces or rewrites the catalog between reads.

Analysis features include:

- inclusive and exclusive (self) time trees for manual and auto spans, with nested manual span subtraction and automatic auto-span tree reconstruction;
- explicit causal flows (`flow_id` + `FLOW_START`/`FLOW_STEP`/`FLOW_END`) and separate inferred temporal overlaps (same-thread overlaps without a shared flow ID);
- per-site, per-category, and per-thread rollups with p50/p95/p99, hitches, dropped frames, and all five loss counters;
- WWDC hitch summaries and watchdog freeze attribution;
- capture-to-capture comparison with per-site/flow deltas, loss deltas, watchdog freeze deltas, and a regression exit code;
- exports: compact TTY and `schema_version: 1` JSON, Perfetto Chrome-trace JSON (metadata, fractional-µs timestamps, enclosing-slice flow binding, hitch/watchdog args), uniform-schema NDJSON sorted by `(ts_ns, tid, seq)`, and folded stacks charged by exclusive self time in microseconds.

## 9. Verification and Public References

Verification covers wire-format rules, corrupt/truncated input handling, double-read live snapshots, ring-wrap and multi-thread stress, fork and `SIGKILL` behavior, zero-allocation hot paths, WWDC-style hitch/120 Hz deadline behavior, watchdog debugger suppression, and macOS/iOS/Linux display cadence paths. Deterministic tests live in the repository's `trace/` and `cli/` test suites, with steady-state measurements in `bench/`.

Public background and prior art:

- [`MartinMikusat/blood`](https://github.com/MartinMikusat/blood) — compiler, runtime, and recording API
- Apple Developer Documentation: [Understanding hitches in your app](https://developer.apple.com/documentation/quartzcore/understanding-hitches-in-your-app) and WWDC render-loop guidance (Hitch Time Ratio, ProMotion/CADisplayLink)
- LLVM XRay — <https://llvm.org/docs/XRay.html>
- NanoLog — <https://github.com/PlatformLab/NanoLog>
- Perfetto trace format — <https://perfetto.dev/docs/reference/trace-packet-proto>
- Go execution tracer / FlightRecorder — <https://go.dev/blog/execution-traces-2024>
- Wayland `wl_output` protocol documentation — <https://wayland.freedesktop.org/docs/html/apa.html>

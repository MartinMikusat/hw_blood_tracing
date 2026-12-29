Status: normative

# Blood Trace Binary Format v1 (`BTR1` / `BTRM`)

Version: 1  
Byte order: little-endian  
Alignment: fields are tightly packed; no implicit padding beyond the reserved words listed below

This document is the normative wire specification for Blood trace captures:

- **`BTR1`** (`.btr`): a complete, self-contained snapshot written at exit, on a hitch/crash trigger, or on demand.
- **`BTRM`** (`.btrm`): a fixed-size shared-memory flight recorder mapped by a live process and decoded with a double-read snapshot protocol.

All integer fields are unsigned little-endian unless stated otherwise. Strings are raw UTF-8 byte sequences without NUL terminators. All sizes and offsets are in bytes.

## 1. Magic Values, Versions, and Enumerations

| Name | Value | Meaning |
|---|---:|---|
| `BTR1_MAGIC` | `0x31525442` | ASCII `BTR1` in little-endian byte order (`42 54 52 31`) |
| `BTRM_MAGIC` | `0x4d525442` | ASCII `BTRM` in little-endian byte order (`42 54 52 4d`) |
| `VERSION` | `1` | Current format version for both files |

### 1.1 Header flags (`u32`)

| Bit | Name | Value | Meaning |
|---:|---|---:|---|
| 0 | `TRACE_HEADER_FLAG_CRASH` | `1` | Snapshot was produced by a crash handler |
| 1 | `TRACE_HEADER_FLAG_HITCH` | `2` | Snapshot was triggered by hitch detection or a watchdog freeze |
| 2 | `TRACE_HEADER_FLAG_AUTO_CATALOG` | `4` | An auto-instrumentation catalog is present |
| 3 | `TRACE_HEADER_FLAG_CATALOG_TRUNCATED` | `8` | Auto catalog exceeded the live file's fixed region; only leading entries were kept |

All other header flag bits are reserved and must be zero when written.

### 1.2 Record kinds (`u8`)

| Value | Name | Meaning |
|---:|---|---|
| 1 | `TRACE_REC_AUTO_SPAN` | Compiler-instrumented function span |
| 2 | `TRACE_REC_MANUAL_SPAN` | Manual span |
| 3 | `TRACE_REC_INSTANT` | Point-in-time event |
| 4 | `TRACE_REC_FLOW_START` | Explicit causal flow start |
| 5 | `TRACE_REC_FLOW_STEP` | Explicit causal flow step |
| 6 | `TRACE_REC_FLOW_END` | Explicit causal flow end |
| 7 | `TRACE_REC_ASYNC_INTERVAL` | Async interval with explicit start/duration |
| 8 | `TRACE_REC_COUNTER` | Counter sample (`arg0` carries the value) |

### 1.3 Record flags (`u8`)

| Bit | Name | Value | Meaning |
|---:|---|---:|---|
| 0 | `TRACE_FLAG_DEADLINE` | `1` | Span has a deadline (`arg_meta` carries the deadline in ns) |
| 1 | `TRACE_FLAG_HITCH` | `2` | Record represents a deadline miss, hitch, or watchdog freeze |
| 2 | `TRACE_FLAG_UNWOUND` | `4` | Auto span exited out of LIFO order (non-local unwind/recovery) |
| 3 | `TRACE_FLAG_GPU` | `8` | GPU-related record |
| 4 | `TRACE_FLAG_DROPPED` | `16` | Frame/flow was dropped before presentation |

All other record flag bits are reserved and must be zero when written.

### 1.4 Section kinds (`u32`, `BTR1` only)

| Value | Name | Payload |
|---:|---|---|
| 1 | `TRACE_SEC_MANUAL_SITES` | Manual site name/category table |
| 2 | `TRACE_SEC_AUTO_CATALOG` | Auto function catalog |
| 3 | `TRACE_SEC_THREADS` | Per-thread summary records |
| 4 | `TRACE_SEC_MANUAL_RECORDS` | Manual records for one thread |
| 5 | `TRACE_SEC_AUTO_RECORDS` | Auto records for one thread |
| 6 | `TRACE_SEC_LOSS_SUMMARY` | Process-wide loss counters |

Writers emit only kinds `1..6`. Readers must bounds-check every section payload before parsing; unknown kinds are treated as opaque bounded payloads and skipped.

### 1.5 Clock domains (`u32`)

| Value | Name | Meaning |
|---:|---|---|
| 0 | `TRACE_CLOCK_UNKNOWN` | Unknown/unspecified clock |
| 1 | `TRACE_CLOCK_UPTIME_RAW` | Apple `CLOCK_UPTIME_RAW` (macOS/iOS) |
| 2 | `TRACE_CLOCK_MONOTONIC` | Linux monotonic clock |
| 3 | `TRACE_CLOCK_QPC` | Windows QueryPerformanceCounter |

### 1.6 Watchdog auto-function marker (`u64`)

`TRACE_WATCHDOG_AUTO_BIT = 0x8000_0000_0000_0000` (bit 63). It qualifies the low 32-bit descriptor in a `watchdog.freeze` record's `arg1`; see Section 6.

## 2. `BTR1` (`.btr`) File Layout

A `BTR1` file consists of:

1. A fixed 96-byte header at offset `0`.
2. A contiguous sequence of `section_count` sections starting at offset `96`.
3. No trailing bytes after the last section payload.

Each section starts with a 16-byte header, immediately followed by its payload:

| Offset in section | Size | Field |
|---:|---:|---|
| `0x00` | 4 | `kind` (`u32`) |
| `0x04` | 4 | reserved (`u32`, zero) |
| `0x08` | 8 | `payload_bytes` (`u64`) |
| `0x10` | `payload_bytes` | payload bytes |

Section headers and payloads are tightly packed with no alignment padding between sections. The canonical writer order is: `SEC_MANUAL_SITES` (`1`), optional `SEC_AUTO_CATALOG` (`2`), `SEC_THREADS` (`3`), then for each thread one `SEC_MANUAL_RECORDS` (`4`) followed by one `SEC_AUTO_RECORDS` (`5`), and finally `SEC_LOSS_SUMMARY` (`6`).

### 2.1 `BTR1` 96-byte header

| Offset | Size | Field | Notes |
|---:|---:|---|---|
| `0x00` | 8 | `magic` | `0x31525442` (`BTR1`) |
| `0x08` | 4 | `version` | Must be `1` |
| `0x0c` | 4 | `flags` | Header flag bitmask (Section 1.1) |
| `0x10` | 4 | `clock_domain` | Clock domain enum (Section 1.5) |
| `0x14` | 4 | reserved | Writer stores a 64-bit clock word at `0x10`; upper 32 bits are zero |
| `0x18` | 8 | `clock_freq_hz` | Clock frequency in Hz (`1_000_000_000` for nanosecond timestamps) |
| `0x20` | 8 | `anchor_mono_ns` | Monotonic anchor timestamp in ns |
| `0x28` | 8 | `anchor_wall_ns` | Wall-clock anchor timestamp in ns |
| `0x30` | 8 | `pid` | Process ID that wrote the snapshot |
| `0x38` | 16 | `image_id` | 16-byte build ID (Mach-O `LC_UUID` or ELF `NT_GNU_BUILD_ID`; `BTR1` fallback if unavailable) |
| `0x48` | 8 | `text_load_addr` | Image base used by relative auto function offsets |
| `0x50` | 4 | `section_count` | Number of sections following the header |
| `0x54` | 4 | `header_bytes` | Must be `96` |
| `0x58` | 8 | reserved | Zero |
| `0x60` | — | end of header | Sections begin at offset `96` |

The writer emits header words sequentially and writes the `BTR1` magic first; the reader must validate magic, version, full 96-byte header, and `header_bytes == 96` before using any header field.

### 2.2 `SEC_MANUAL_SITES` (kind `1`)

Payload layout:

| Offset | Size | Field |
|---:|---:|---|
| `0x00` | 4 | `count` (`u32`) |
| `0x04` | 4 | reserved/padding (zero; writer stores an 8-byte word) |
| `0x08` | variable | `count` site entries |

Each site entry is variable length:

| Offset in entry | Size | Field |
|---:|---:|---|
| `0x00` | 4 | `site_id` (`u32`, 1-based manual site index) |
| `0x04` | 2 | `name_len` (`u16`) |
| `0x06` | 2 | `cat_len` (`u16`) |
| `0x08` | `name_len` | `name` bytes (UTF-8, not NUL-terminated) |
| `0x08 + name_len` | `cat_len` | `cat` bytes (UTF-8, not NUL-terminated) |

Entry size is `8 + name_len + cat_len`. The payload ends exactly after the last entry. Runtime interning limits names to 64 bytes and categories to 32 bytes.

### 2.3 `SEC_AUTO_CATALOG` (kind `2`)

Payload layout:

| Offset | Size | Field |
|---:|---:|---|
| `0x00` | 16 | `image_id` (must equal header `image_id`) |
| `0x10` | 4 | `count` (`u32`) |
| `0x14` | 4 | reserved/padding (zero; writer stores an 8-byte word) |
| `0x18` | variable | `count` catalog entries |

Each catalog entry is variable length:

| Offset in entry | Size | Field |
|---:|---:|---|
| `0x00` | 4 | `fn_rel` (`u32`, relative to header `text_load_addr`) |
| `0x04` | 4 | `line` (`u32`) |
| `0x08` | 2 | `name_len` (`u16`) |
| `0x0a` | 2 | `file_len` (`u16`) |
| `0x0c` | `name_len` | `name` bytes (UTF-8, not NUL-terminated) |
| `0x0c + name_len` | `file_len` | `file` bytes (UTF-8, not NUL-terminated) |

Entry size is `12 + name_len + file_len`. Payload size is `24 + sum(entry sizes)`. Multiple entries may share one `fn_rel` (for example due to identical-code folding or aliases); readers should resolve all entries for that key. In `BTRM` the same catalog prefix uses a full `u64` count at offset `0x10` instead of `u32 + padding`; see Section 3.4.

### 2.4 `SEC_THREADS` (kind `3`)

Payload layout:

| Offset | Size | Field |
|---:|---:|---|
| `0x00` | 4 | `count` (`u32`) |
| `0x04` | 4 | reserved/padding (zero; writer stores an 8-byte word) |
| `0x08` | `count * 64` | thread entries |

Each 64-byte thread entry:

| Offset in entry | Size | Field | Meaning |
|---:|---:|---|---|
| `0x00` | 8 | `tid` | OS thread ID |
| `0x08` | 8 | `flags` | `1` = live/alive at snapshot, `0` = retired |
| `0x10` | 8 | `manual_records` | Retained manual records for this thread |
| `0x18` | 8 | `auto_records` | Retained auto records for this thread |
| `0x20` | 8 | `suppressed` | Filtered/suppressed auto records |
| `0x28` | 8 | `overwritten` | Retained records lost to ring wrap/replacement |
| `0x30` | 8 | `incomplete` | Torn/incomplete records observed during snapshot |
| `0x38` | 8 | `shadow_overflows` | Auto shadow-stack depth overflows |

Payload size is `8 + count * 64`.

### 2.5 `SEC_MANUAL_RECORDS` (kind `4`) and `SEC_AUTO_RECORDS` (kind `5`)

Both record sections start with a 16-byte per-thread header:

| Offset | Size | Field |
|---:|---:|---|
| `0x00` | 8 | `tid` (`u64`) |
| `0x08` | 8 | `count` (`u64`) |
| `0x10` | `count * stride` | records |

Manual records use `stride = 64`; auto records use `stride = 32`.

Every record starts with the same 32-byte prefix:

| Offset | Size | Field |
|---:|---:|---|
| `0x00` | 8 | `seq` | Per-thread, per-ring 1-based sequence number |
| `0x08` | 8 | `start_ns` | Start timestamp in ns |
| `0x10` | 8 | `dur_ns` | Duration in ns for span/interval kinds; otherwise typically `0` |
| `0x18` | 4 | `site_id` | Manual site ID or auto catalog `fn_rel` |
| `0x1c` | 1 | `flags` | Record flag bitmask (Section 1.3) |
| `0x1d` | 1 | `kind` | Record kind (Section 1.2) |
| `0x1e` | 2 | `depth` | Nesting depth (`u16`) |

Manual records append four 64-bit payload fields (total 64 bytes):

| Offset | Size | Field |
|---:|---:|---|
| `0x20` | 8 | `flow_id` |
| `0x28` | 8 | `arg0` |
| `0x30` | 8 | `arg1` |
| `0x38` | 8 | `arg_meta` |

Auto records are exactly the 32-byte prefix; `flow_id`, `arg0`, `arg1`, and `arg_meta` are implicitly zero.

Field usage conventions:

- `dur_ns` is effective duration for `AUTO_SPAN`, `MANUAL_SPAN`, and `ASYNC_INTERVAL`; consumers ignore duration for instant/flow/counter records.
- For a deadline span, `arg_meta` stores the deadline period in ns (defaulting to the active refresh period when not explicitly supplied).
- For a counter record, `arg0` carries the counter value.
- For GPU records, `arg_meta` carries GPU queue delay on `ASYNC_INTERVAL` and presentation lateness on `FLOW_END` when `TRACE_FLAG_GPU` is set and `TRACE_FLAG_DROPPED` is clear.
- A watchdog freeze is an `INSTANT` with `TRACE_FLAG_HITCH`; `dur_ns` is `0`, `arg0` is the stall duration, and `arg1` encodes the active descriptor (Section 6).
- A flow end with `TRACE_FLAG_DROPPED` marks a frame/flow that did not reach presentation.

Payload size is `16 + count * stride`.

### 2.6 `SEC_LOSS_SUMMARY` (kind `6`)

Payload is exactly 40 bytes:

| Offset | Size | Field |
|---:|---:|---|
| `0x00` | 8 | `suppressed` |
| `0x08` | 8 | `overwritten` |
| `0x10` | 8 | `incomplete` (includes dropped threads) |
| `0x18` | 8 | `shadow_overflows` |
| `0x20` | 8 | `dropped_sites` |

The snapshot writer combines process-retired loss counters with the live per-thread counters captured in `SEC_THREADS`.

## 3. `BTRM` (`.btrm`) Live Shared-Memory Layout

`BTRM` is a fixed-size file intended to be mapped `MAP_SHARED` by the writer and read concurrently by an external reader. The canonical file size is **3,145,728 bytes (3 MiB)**. The kernel owns the pages, so published records survive `SIGKILL` without a flush.

### 3.1 File regions

| Region | Offset | Size | Contents |
|---|---:|---:|---|
| Header | `0` | `4,096` | Fixed header and reserved words |
| Manual sites | `sites_off` = `4,096` | `131,072` | 1,024 slots × 128 bytes |
| Auto catalog | `catalog_off` = `135,168` | `524,288` | Prefix + variable catalog entries, bounded by `catalog_bytes` |
| Thread slots | `threads_off` = `659,456` | `max_threads * thread_stride` | Canonical: 16 × 135,168 = 2,162,688 bytes |
| Trailing reserved | `2,822,144` | `323,584` | Reserved/padding to 3 MiB |

Offsets above are the canonical v1 values written by the runtime. Readers must use the header offsets/capacities and validate them as described in Section 7.

### 3.2 `BTRM` header (first 4,096 bytes)

| Offset | Size | Field | Canonical value / meaning |
|---:|---:|---|---|
| `0x00` | 8 | `magic` | `0x4d525442` (`BTRM`), stored last with release ordering during initialization |
| `0x08` | 4 | `version` | `1` |
| `0x0c` | 4 | `flags` | Header flag bitmask; runtime ORs flags via a 64-bit CAS at offset `0x08` preserving `version` |
| `0x10` | 4 | `clock_domain` | Clock domain enum; upper 32 bits at `0x14` are reserved/zero |
| `0x14` | 4 | reserved | Zero |
| `0x18` | 8 | `clock_freq_hz` | `1_000_000_000` |
| `0x20` | 8 | `anchor_mono_ns` | Monotonic anchor in ns |
| `0x28` | 8 | `anchor_wall_ns` | Wall-clock anchor in ns |
| `0x30` | 8 | `pid` | Owner process ID |
| `0x38` | 16 | `image_id` | 16-byte build ID |
| `0x48` | 8 | `text_load_addr` | Image base for auto function offsets |
| `0x50` | 8 | `max_threads` | Canonical `16`; reader validates `1..256` |
| `0x58` | 8 | `manual_cap` | Canonical `1024`; power of two, `1..65536` |
| `0x60` | 8 | `auto_cap` | Canonical `2048`; power of two, `1..65536` |
| `0x68` | 8 | `site_count` | Number of published manual site slots |
| `0x70` | 8 | `catalog_bytes` | Published catalog byte length (`0` = absent/hidden during rewrite) |
| `0x78` | 8 | `thread_count` | Number of published thread slots |
| `0x80` | 8 | `retired_suppressed` | Process-retired suppressed count |
| `0x88` | 8 | `retired_overwritten` | Process-retired overwritten count |
| `0x90` | 8 | `dropped_threads` | Threads that could not register (reported as `incomplete`) |
| `0x98` | 8 | `retired_overflow` | Process-retired shadow-stack overflow count |
| `0xa0` | 8 | `dropped_sites` | Manual site interning failures |
| `0xa8` | 8 | `sites_off` | Canonical `4,096` |
| `0xb0` | 8 | `catalog_off` | Canonical `135,168` |
| `0xb8` | 8 | `catalog_cap` | Canonical `524,288` |
| `0xc0` | 8 | `threads_off` | Canonical `659,456` |
| `0xc8` | 8 | `thread_stride` | Canonical `135,168` |
| `0xd0` | `3,888` | reserved | Zero through offset `4,095` |

### 3.3 Manual site slots (`sites_off`, 128 bytes each)

Each 128-byte slot at `sites_off + (site_id - 1) * 128`:

| Offset in slot | Size | Field |
|---:|---:|---|
| `0x00` | 8 | `state` (`u64`): `1` = published; any other value is unpublished/in-progress |
| `0x08` | 4 | `site_id` (`u32`, must equal `slot_index + 1`) |
| `0x0c` | 2 | `name_len` (`u16`, at most 64) |
| `0x0e` | 2 | `cat_len` (`u16`, at most 48 in the live slot; runtime interning caps categories at 32) |
| `0x10` | 64 | `name` bytes, raw UTF-8, not NUL-terminated |
| `0x50` | 48 | `cat` bytes, raw UTF-8, not NUL-terminated |
| `0x80` | — | end of slot |

The writer fills the ID, lengths, and strings, then publishes `state = 1` with release ordering. Readers skip slots whose `state != 1` and validate `site_id == slot_index + 1`, length bounds, and UTF-8 within the slot.

### 3.4 Auto catalog region (`catalog_off`, capacity `catalog_cap`)

The published prefix at `catalog_off` has length `catalog_bytes` (header `0x70`):

| Offset from catalog start | Size | Field |
|---:|---:|---|
| `0x00` | 16 | `image_id` (must equal header `image_id`) |
| `0x10` | 8 | `count` (`u64`, unlike the `BTR1` `u32 + padding` form) |
| `0x18` | variable | `count` entries, each identical to the `BTR1` catalog entry layout |

Catalog entry layout is `12 + name_len + file_len` bytes as in Section 2.3. `catalog_bytes` includes the 24-byte prefix. The writer publishes `catalog_bytes = 0` before rewriting the catalog in place, writes entries for as many whole descriptors as fit in `catalog_cap`, and then publishes the new length with release ordering. It sets `TRACE_HEADER_FLAG_AUTO_CATALOG` when a catalog is present and `TRACE_HEADER_FLAG_CATALOG_TRUNCATED` when not all descriptors fit.

### 3.5 Thread slots (`threads_off`, stride `thread_stride`)

Canonical thread slot layout (relative to slot base):

| Offset in slot | Size | Field |
|---:|---:|---|
| `0x00` | 8 | `tid` (`u64`) |
| `0x08` | 8 | `alive` (`u64`): `1` = live, `0` = retired |
| `0x10` | 8 | `manual_hw` (`u64`): manual ring high-water sequence |
| `0x18` | 8 | `auto_hw` (`u64`): auto ring high-water sequence |
| `0x20` | 8 | `suppressed` (`u64`) |
| `0x28` | 8 | `overflow` (`u64`): shadow-stack overflows |
| `0x30` | 4,048 | reserved/padding through `0xfff` |
| `0x1000` | `manual_cap * 64` | Manual ring (canonical 1,024 × 64 = 65,536 bytes) |
| `0x1000 + manual_cap * 64` | `auto_cap * 32` | Auto ring (canonical 2,048 × 32 = 65,536 bytes; base `0x11000` = 69,632) |
| `0x21000` | — | end of slot (canonical stride 135,168) |

For canonical capacities, `thread_stride = 4096 + 1024*64 + 2048*32 = 135,168`.

The decoder maps `alive` to the thread `flags` field, `overflow` to `shadow_overflows`, and initializes global loss from header counters `0x80..0xa0`, adding each live thread's counters and ring-scan losses. `dropped_threads` at `0x90` is reported in the `incomplete` loss slot.

### 3.6 Ring slot layout and seqlock protocol

Manual and auto rings are arrays of fixed-width slots:

- Manual slot: 64 bytes, first 32 bytes identical to auto, plus `flow_id`, `arg0`, `arg1`, `arg_meta` at offsets `0x20`, `0x28`, `0x30`, `0x38`.
- Auto slot: 32 bytes (the common prefix only).

Ring capacity is a power of two. Slot index for sequence `seq >= 1` is `(seq - 1) & (cap - 1)`. Sequence `0` is reserved to mean "not published / being written".

Writer protocol for one slot (`trace_publish`):

1. Advance the writer-local sequence counter to `seq` (1-based).
2. Store `slot[0x00] = 0` with release ordering.
3. Store all payload words (`0x08..0x1f`, plus `0x20..0x3f` for manual) with release ordering.
4. Store `slot[0x00] = seq` with release ordering.
5. Store the ring high-water `hw = seq` with release ordering (and mirror the suppressed counter to the live slot when applicable).

The protocol uses per-word release/acquire ordering rather than a separate fence, avoiding an ARM64 `dmb ish` on the publish path. A reader that observes any new payload word with acquire ordering synchronizes with the writer's release sequence, so the initial `slot = 0` is ordered before its recheck and the reader can reject a torn slot if the recheck is not the expected sequence.

High-water is a monotonic count, not a wrapped index. If `hw > cap`, the retained window is sequences `(hw - cap + 1)..hw`; older sequences are overwritten.

### 3.7 Live double-read consistency protocol

A live `.btrm` file is read twice into two complete snapshots, `snap1` and `snap2` (for example, two sequential reads of the file). The decoder then:

1. Validates the layout and metadata of `snap2` (magic, version, header bounds, capacities, offsets, stride, site table, catalog, image ID).
2. Re-validates layout and metadata of `snap1`, and compares stable header identity fields across both reads:
   - `magic` and `version` (`0x00..0x0b`);
   - clock domain, clock frequency, anchors, and PID (`0x10..0x37`);
   - `image_id` (`0x38..0x47`);
   - `max_threads`, `manual_cap`, `auto_cap` (`0x50..0x67`);
   - layout offsets, `catalog_cap`, and `thread_stride` (`0xa8..0xcf`);
   - `catalog_bytes` (`0x70`) and, if non-zero, the entire published catalog region.
   Flags (`0x0c..0x0f`), `text_load_addr` (`0x48..0x4f`), `site_count` (`0x68..0x6f`), `thread_count` (`0x78..0x7f`), and loss counters (`0x80..0xa7`) may change between reads. A catalog rewrite between reads fails with a catalog section error so the caller can retry a fresh pair.
3. Returns metadata decoded from `snap1` after pre-validating `snap2` metadata and requiring the image ID, layout, and published catalog to match across both reads.
4. For each thread slot index below `min(thread_count, max_threads)`:
   - If `snap1` and `snap2` disagree on `tid`, the slot was recycled/reused. Reset `suppressed` and `shadow_overflows`, count `manual_hw + auto_hw` prior records as overwritten, and skip both rings.
   - Otherwise, for each ring, compute `skipped = max(hw - cap, 0)` and count `skipped` as overwritten. Iterate expected sequences `expected = skipped + 1 .. hw`, with slot index `(expected - 1) & (cap - 1)`:
     - Accept and decode the slot only when `snap1.seq == expected` and the entire slot bytes (sequence + payload, full stride) are identical in `snap1` and `snap2`.
     - If `snap1.seq >= expected` but the slot did not match (torn, changed, or advanced), count the record as overwritten.
     - If `snap1.seq < expected`, count the record as incomplete.
   - Add the thread's suppressed, overwritten, incomplete, and shadow-overflow counts to the loss summary.

`decode_trace_file_live` can fail with `BadSection` when the header/catalog changed between reads; callers retry a fresh pair up to three times (four total attempts) because a writer may have replaced the capture between reads. `decode_trace_file` also supports a single stable buffer for non-live use.

### 3.8 `BTR1` snapshot copy protocol (writer side)

The `BTR1` snapshot writer holds the runtime registry lock while copying each thread's retained ring window into compact scratch space:

- For each expected sequence `lo..hw` (`lo = hw > cap ? hw - cap + 1 : 1`), it reads the slot sequence with acquire ordering, copies payload words with acquire ordering, then rechecks the sequence with acquire ordering.
- It accepts the record only when both the first and last sequence reads equal `expected`, writing the record with `seq = expected`.
- If a sequence read is ahead of `expected`, it increments `overwritten`; otherwise a torn slot increments `incomplete`.
- The compacted records are then emitted as `SEC_MANUAL_RECORDS` / `SEC_AUTO_RECORDS` in the order retained by each thread.

## 4. `BTR1` Header Flags and Section Presence

The writer sets `TRACE_HEADER_FLAG_AUTO_CATALOG` whenever a non-empty auto catalog section is emitted. `TRACE_HEADER_FLAG_HITCH` marks a hitch-triggered snapshot and `TRACE_HEADER_FLAG_CRASH` marks a crash-handler snapshot. `TRACE_HEADER_FLAG_CATALOG_TRUNCATED` is meaningful for live `BTRM` catalogs; a complete `BTR1` snapshot normally includes all catalog entries.

For a `BTR1` file, `section_count` is `4 + 2 * thread_count` when an auto catalog is present, or `3 + 2 * thread_count` without one (manual sites, optional auto catalog, threads, per-thread manual/auto records, loss summary).

## 5. Decoder Safety Requirements

Readers of untrusted `.btr`/`.btrm` files must follow these rules and must never trap, panic, or read out of bounds on corrupt or truncated input. Failures are reported as typed decode errors (`Truncated`, `BadMagic`, `BadVersion`, `BadHeaderBytes`, `ImageIdMismatch`, `BadSection`, `BadUtf8`, `CountOverflow`).

1. **Bounds checking:** Every field read must verify `offset <= length` and `size <= length - offset` without overflow. Reject truncated headers, section headers, payloads, strings, records, and BTRM regions.
2. **Header validation:** Require a 96-byte `BTR1` header with `version == 1` and `header_bytes == 96`. Require `BTRM` magic, `version == 1`, and at least 4,096 bytes of header before reading header fields.
3. **Section validation:** For every `BTR1` section, validate the 16-byte section header and full payload bounds, then require each known section payload to be consumed exactly. Reject any trailing bytes after the last section. Unknown section kinds may be skipped only after their full payload bounds are validated.
4. **Count validation:** Validate every count against the remaining payload before iterating or allocating: manual sites need at least `8` bytes per entry (`count * 8 <= payload - 8`), threads need `64` bytes per entry (`count * 64 <= payload - 8`), records need `stride` bytes per entry (`count * stride <= payload - 16`), and auto catalog entries need at least `12` bytes (`count <= (payload - 24) / 12`). Use saturating/overflow-checked arithmetic.
5. **UTF-8 validation:** Validate every string byte sequence as UTF-8 and reject invalid sequences with the string offset. Do not assume NUL termination.
6. **Image ID verification:** The 16-byte `image_id` in `SEC_AUTO_CATALOG` (`BTR1`) or the live catalog prefix (`BTRM`) must exactly equal the header `image_id`; otherwise reject with `ImageIdMismatch`. This prevents mixing records from one binary with a catalog from another.
7. **`BTRM` layout validation:** Require `manual_cap` and `auto_cap` to be non-zero powers of two no greater than `65,536`; require `max_threads` in `1..256`; require `sites >= 4,096` and at least `131,072` bytes for the site table; require `catalog >= sites + 131,072`; require `catalog_bytes <= catalog_cap`; require `threads >= catalog + catalog_cap`; require `thread_stride >= 4,096 + manual_cap*64 + auto_cap*32`; and require the file to cover the site table, catalog capacity, and `max_threads * thread_stride` thread bytes (saturating multiply).
8. **Site and catalog validation:** In `BTRM`, skip unpublished site slots (`state != 1`), require `site_id == slot_index + 1`, require `name_len <= 64` and `cat_len <= 48`, and bound UTF-8 checks to the fixed slot fields. In both formats, require catalog entries to fit exactly within the published catalog bytes.
9. **Ring validation:** For live `BTRM`, clamp `thread_count` to `max_threads`, detect slot reuse by `tid` change, and accept a ring slot only when its expected sequence and full slot bytes are stable across both reads. Count skipped/wrapped, overwritten, and incomplete records as described in Section 3.7 rather than trusting raw counts to index memory.
10. **No unchecked work on malformed data:** Validate counts and bounds before loops or allocations; reject malformed input early with a typed error.

## 6. Watchdog Freeze Record Encoding

A watchdog freeze is published as a manual-ring record with:

- `kind = TRACE_REC_INSTANT` (`3`)
- `flags = TRACE_FLAG_HITCH` (`2`)
- `site_id` interning the name `watchdog.freeze` in category `watchdog`
- `dur_ns = 0`
- `start_ns` = observation timestamp `now` in the monotonic clock domain
- `arg0` = `stall_ns`, the elapsed time since the watched thread's last heartbeat (`now - heartbeat_ns`)
- `arg1` = active descriptor (see below)
- `arg_meta` = `in_flight_ns`, the duration of the watched thread's active span at observation time (`now - active_start`, or `0` if unavailable)
- `tid` = publishing (polling) thread's OS thread ID; the freeze is published on the polling thread so the watched thread may remain blocked throughout the dump
- `depth` = publishing thread's TLS trace depth at publication

`arg1` encoding:

| Condition | Meaning |
|---|---|
| `arg1 == 0` | No active span was observed (`<idle>`) |
| `arg1 & TRACE_WATCHDOG_AUTO_BIT != 0` | Bit 63 set: low 32 bits are an auto catalog `fn_rel` key; resolve against `SEC_AUTO_CATALOG`/live catalog to a function name and source location |
| `arg1 & TRACE_WATCHDOG_AUTO_BIT == 0` | Bit 63 clear: low 32 bits are a manual `site_id` (1-based); resolve against the manual site table |

Bits `32..62` of `arg1` are reserved/zero. The runtime sets `arg1` from the watched thread's top manual active span (bounded 16-entry stack) or, when no manual span is active, the top auto shadow-stack frame (bounded 256 frames), setting bit 63 for the auto case.

Decoders count a watchdog freeze record with positive `arg0` as a critical stall: it contributes one warning and one critical, and adds `arg0` (`stall_ns`) as excess time to the hitch summary and rolling window. In the absence of an active descriptor, decoders display `<idle>`; unresolved auto IDs display `<auto:0x...>` and unresolved manual IDs display `<site:$id>`.

## 7. Summary of Writer/Reader Contract

- Writers emit little-endian v1 files with the exact offsets above, valid UTF-8 strings, matching image IDs, and exact section/catalog lengths.
- `BTR1` snapshots are complete self-describing files with a 96-byte header and exact section payloads.
- `BTRM` live files are fixed-size shared mappings with atomic publication (magic last, header flags ORed atomically, per-slot seqlock, high-water last).
- Readers validate all bounds, counts, UTF-8, image IDs, layout constraints, and live double-read stability before exposing records.

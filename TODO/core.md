Ingest, redaction, disk buffering, prioritized outbox, batch framing and
outbound-443 shipping CLI for `podlog`.

# T-003: Implement byte-safe line ingest, pre-buffer redaction, line-aligned resume and segmented disk buffer (GitHub #2)

**Source:** GitHub #2
**Category:** feature
**Milestone:** M1
**Priority:** P1
**Effort:** M
**Status:** open

## Problem

Log files may hold invalid UTF-8 bytes, over-long lines, secrets and
rotations during outages. GitHub `#2` requires: byte-safe reading (never
failing on invalid UTF-8), a 64 KiB line cap emitting a marker record and
counter, versioned redaction before disk buffering and again at send time,
line-aligned resume that drops partial first lines after rotation or
truncation, a durable position file replace (`sync_all`, rename, dir
`sync_all`), sink-level filtering with producer file output off, and a
capped segmented disk buffer that drops oldest shipped (or oldest with a
gap record `{from, to, bytes}`) without ever blocking producers.

## Premise

Read GitHub `#2` on 2026-12-01. Clean-room implementation in 0BSD from the
specification in `#2`; do not copy GPL donor code.

## Approach

1. Build a byte-based line reader enforcing a 64 KiB line limit with
   marker records and drop counters, applying lossy UTF-8 conversion only
   after framing.
2. Run versioned secret redaction both on ingest (before disk write) and
   on drain (before transmit) so newly added patterns cover buffered data.
3. Implement segmented storage with durable position checkpoints,
   line-start alignment on resume and non-blocking oldest-segment eviction
   with gap records.
4. Add all acceptance tests from `#2`: mid-line `eyJ` token resume,
   200 KiB line marker, 10x cap overflow without blocking, added redaction
   pattern at send time, level filter and offset-past-EOF gap handling.

## Prove

```sh
cargo test -p podlog-core ingest
```

# T-004: Implement sans-IO classified outbox, latest-value slots, sequence-ordered spill, retention and ACK deletion (GitHub #3)

**Source:** GitHub #3
**Category:** feature
**Milestone:** M1
**Priority:** P1
**Effort:** M
**Status:** open

## Problem

One shared FIFO lets log bursts starve heartbeats and acknowledgements and
fills memory with stale gauges. GitHub `#3` requires a pure sans-IO outbox
with classes `ctl`, `state`, `counter` (latest-value slots sent before
queued lanes), `log` and `event` (bounded FIFO lanes spilling to disk),
`before` barriers so a slot never overtakes a queued snapshot, a separate
ACK reader task, disk keys ordered by `(stream, monotonic sequence)`, a
format byte plus 8-byte big-endian enqueue timestamp for retention
(safely reading unstamped >= 8-byte records), and deletion only after
receiver ACK.

## Premise

Read GitHub `#3` on 2026-12-01. Pure sans-IO state machine allows
deterministic testing with no network I/O.

## Approach

1. Implement `Outbox` with `Place::Latest(Slot)` and
   `Place::Queued { lane, before }` returning `Err(Full)` so callers pick
   spill/drop/close policy.
2. Key disk buffer records by `(stream, seq)` with a leading format byte
   and 8-byte big-endian enqueue timestamp; enforce retention on drain and
   delete only upon receiver ACK.
3. Add tests for 10,000 stalled gauge updates, full-lane spill with
   unblocked gauge delivery, snapshot `before` barrier, 2 s blocked writer
   with timely ACK handling, clean drain on close, 1,000 shuffled records
   draining in sequence order, unstamped >= 8-byte compatibility and crash
   recovery between send and ACK.

## Prove

```sh
cargo test -p podlog-core outbox
```

# T-005: Implement codec-tagged batch framing, only-if-smaller compression, bounded inflate and drain threshold (GitHub #1)

**Source:** GitHub #1
**Category:** feature
**Milestone:** M2
**Priority:** P1
**Effort:** M
**Status:** open

## Problem

GitHub `#1` specifies batch frame `{ codec: u8 (0 raw, 1 deflate),
raw_len: u32, wire_len: u32, body }`. The sender must compress only
non-opaque batches of at least 128 bytes when `c.len() + 8 < batch.len()`,
offer a per-sink raw switch for length-oracle defense, and flush without
waiting below `HIGH_WATER` (256 KiB). The receiver must enforce
`MAX_BATCH` and `MAX_WIRE`, reject unknown codecs and mismatched raw
lengths with distinct errors, and bound deflate expansion at `raw_len + 1`
bytes.

## Premise

Read GitHub `#1` on 2026-12-01. `pod-gzip` / pure-Rust `flate2` keeps
musl static linking clean.

## Approach

1. Implement frame encoder/decoder with distinct error variants for
   unknown codec, `wire_len > MAX_WIRE`, `raw_len > MAX_BATCH`, codec 0
   length mismatch, truncated stream, trailing bytes and inflate overflow.
2. Add a counting writer test proving a decompression bomb stops at
   `raw_len + 1` bytes, plus a planted-defect verification that an
   unbounded inflate fails the test.
3. Add table tests for 100 B, 16 KiB random, 16 KiB JSONL and pre-gzipped
   inputs, plus `HIGH_WATER` stalled-sink backpressure into the disk
   buffer.

## Prove

```sh
cargo test -p podlog-core framing
```

# T-006: Implement podlog ship --config FILE over outbound 443 with OTLP, JSONL and rate caps (GitHub #4)

**Source:** GitHub #4
**Category:** feature
**Milestone:** M2
**Priority:** P1
**Effort:** L
**Status:** open

## Problem

cfb ask A-X-10 (GitHub `#4`) requires `podlog ship --config FILE` to ship
node logs and metrics (OTLP or JSON lines) over outbound 443 (held link or
HTTPS via `pod-tls` and `pod-proxy`), with per-source line/byte rate caps
emitting interval summary records, secret redaction and 1-hour offline
buffer recovery in order.

## Premise

Read GitHub `#4` on 2026-12-01. `pod-tls`, `pod-proxy`, `pod-manual` and
`pod-testkit` exist in `PodUtils/podcrates` `v0.86.0`.

## Approach

1. Wire `podlog-cli` with `pod-manual` (`ship --config FILE`, `man`) and
   a strict TOML configuration loader.
2. Implement HTTPS/outbound-443 sink transport over `pod-tls` and
   `pod-proxy` with independent read (ACK) and write (chunked batch)
   tasks, plus per-source rate caps emitting interval cut summaries.
3. Prove offline outage recovery (buffered lines delivered in order on
   reconnect), planted token non-egress and burst rate-cap accounting
   against a local loopback collector stand-in.

## Prove

```sh
cargo test -p podlog-cli ship
```

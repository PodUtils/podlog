# podlog

`podlog` ships logs and metrics from a node over outbound 443 with a
bounded disk buffer, secret redaction, rate caps and backpressure.

## Status

Skeleton: design and work record only; no release exists (2026-12-01,
T-001).

## Planned capabilities

* Wire format and test vectors for shipping OTLP or JSON lines over
  outbound 443 (`podlog ship --config FILE`) (GitHub #4, T-002, T-006).
* Byte-safe line ingest capped at 64 KiB, versioned secret redaction both
  before buffering and at send time, line-aligned resume after rotation or
  truncation, and a segmented disk buffer that never blocks producers
  (GitHub #2, T-003).
* Pure sans-IO prioritized outbox with latest-value slots (`ctl`, `state`,
  `counter`) ahead of bounded FIFO lanes (`log`, `event`), sequence-ordered
  disk spill, stamped retention and ACK-gated deletion (GitHub #3, T-004).
* Codec-tagged batch framing (`raw` or `deflate`), only-if-smaller
  compression guard, bounded inflate rejecting decompression bombs at
  `raw_len + 1`, length-oracle raw switch and `HIGH_WATER` drain threshold
  (GitHub #1, T-005).

## Relationship to PodUtils

* `PodUtils/podcrates`: provides shared crates (`pod-gzip`, `pod-tls`,
  `pod-proxy`, `pod-core`, `pod-manual`, `pod-lab`, `pod-todo`,
  `pod-testkit`).
* `PodUtils/podnode` and `PodUtils/podstat`: node agent and outside prober
  that emit and observe `podlog` heartbeats and telemetry.
* `PodUtils/podnet` and `PodUtils/podssh`: transport and held outbound-443
  link layers.

## Documents

* [Agent rules](AGENTS.md)
* [Session handoff](docs/HANDOFF.md)
* [Owner decisions](docs/decisions.md)
* [Hosted sessions](docs/hosted-sessions.md)
* [Maintenance](docs/maintenance.md)
* [Work progress](TODO/PROGRESS.md)
* [Roadmap](TODO/ROADMAP.md)
* [Security](SECURITY.md)

## License

0BSD (`LICENSE`).

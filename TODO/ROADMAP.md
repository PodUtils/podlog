# Roadmap

The milestones of the work record for `podlog`, in order. Open work is an
entry in `TODO/`.

## M0: Bootstrap and wire design

The Cargo workspace, `podlog-todo` member, static musl CI, `publish.yml`
(`crates-io = false`), `pod-manual` CLI shell and the wire format / design
specification with golden test vectors exist (T-001, T-002).

## M1: Ingest, redaction, disk buffer and prioritized outbox

Byte-safe 64 KiB line ingest, versioned pre-buffer and pre-send redaction,
line-aligned resume, sequence-ordered segmented disk buffer with stamped
retention and ACK-gated deletion, and the sans-IO classified outbox pass
unit and crash-recovery tests (T-003, T-004).

## M2: Batch framing, outbound 443 transport and CLI

Codec-tagged bounded-inflate batch framing, `HIGH_WATER` drain threshold,
per-source rate caps, OTLP/JSONL shipping over outbound 443 and
`podlog ship --config FILE` pass integration tests (T-005, T-006).

## M3: Release, offline-outage acceptance and blind QA

One-hour offline outage recovery acceptance, `pod-lab` lanes, POSIX `sh`
installer, blind QA pass, `SHA256SUMS.sigstore.json` and
`ghcr.io/podutils/podlog` publication are verified for the first beta tag.

# Progress

`TODO/INDEX.md` holds 6 entries: 6 open, 0 partial, 0 blocked, 0 done.

This page has the counts, the state, the work order and the questions for
the owner. `docs/HANDOFF.md` has the pins and upstream crate notes. Write
the current state only; git keeps the history.

## State

- Repository is a skeleton on 2026-12-01; no workspace or release exists
  (T-001).
- Open GitHub issues `#1` to `#4` are mapped in `TODO/issues.md` and
  `TODO/github.txt`.
- `.github/workflows/issue-sync.yml` and `scripts/session-start.sh` are
  pinned to `PodUtils/podcrates` `v0.86.0`.

## Work order

Finish each entry, close it in place, update this page in the same commit,
then take the next one.

1. T-001 (P1): Bootstrap Rust workspace, static musl CI, `podlog-todo`
   member and release workflow.
2. T-002 (P1): Write `podlog` wire format, test vectors and design
   specification (GitHub #4).
3. T-003 (P1): Implement byte-safe line ingest, pre-buffer redaction,
   line-aligned resume and segmented disk buffer (GitHub #2).
4. T-004 (P1): Implement sans-IO classified outbox, latest-value slots,
   sequence-ordered spill, retention and ACK deletion (GitHub #3).
5. T-005 (P1): Implement codec-tagged batch framing, only-if-smaller
   compression, bounded inflate and drain threshold (GitHub #1).
6. T-006 (P1): Implement `podlog ship --config FILE` over outbound 443
   with OTLP, JSONL and rate caps (GitHub #4).

## Questions for the owner

None blocking on 2026-12-01.

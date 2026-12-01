# Handoff

Date: 2026-12-01.

## Current state

* Repository status: skeleton only; no Rust workspace or release binary
  exists (T-001).
* GitHub open issues: 4 (`#1` to `#4`). All are mapped in `TODO/issues.md`
  and `TODO/github.txt`.
* `PodUtils/podcrates` pin for watchers and `.github/workflows/issue-sync.yml`:
  `v0.86.0` (`22d1a7557c982b8eb5bef5b8c0e030f5ac54f6ef`).

## Open GitHub issues

| Issue | Kind | Summary | Entries |
| --- | --- | --- | --- |
| #1 | report | Batch framing: codec tag, only-if-smaller deflate, bounded inflate (`raw_len + 1`), `HIGH_WATER` drain, raw switch | T-005 |
| #2 | report | Line-aligned resume, pre-buffer + pre-send versioned redaction, 64 KiB line cap, segmented disk buffer with gap records | T-003 |
| #3 | report | Sans-IO classified outbox (`ctl`, `state`, `counter`, `log`, `event`), sequence-ordered disk buffer, stamped retention, ACK delete | T-004 |
| #4 | tracker | cfb ask A-X-10: ship OTLP/JSONL over outbound 443, 1h offline reconnect, rate caps, `podlog ship --config FILE`, wire test vectors | T-002, T-006 |

## Relevant upstream crates in `PodUtils/podcrates` (`v0.86.0`)

* Existing crates ready to consume on bootstrap: `pod-gzip`, `pod-tls`,
  `pod-proxy`, `pod-core`, `pod-manual`, `pod-lab`, `pod-todo`,
  `pod-testkit`, `pod-time`, `pod-egress`.

## First steps for a fresh session

1. Run `sh scripts/session-start.sh` (or `--no-watchers` plus the two
   `--run-watcher` daemon tasks on Antigravity / Gemini Cloud; see
   `docs/hosted-sessions.md`).
2. Load `. ./scripts/cloud-env.sh`.
3. Follow `TODO/PROGRESS.md`: start with `T-001` (workspace bootstrap),
   `T-002` (wire format and test vectors), then `T-003` through `T-006`.
4. Note donor licence rule on `#2`: `tailsplit` is GPL-3.0-or-later, so
   implement strictly from the clean-room specification in `#2` and never
   copy donor code.

## Open blockers and questions

* No owner ruling blocks any open entry on 2026-12-01.

Workspace setup, build tooling, CI gates and wire specification for
`podlog`.

# T-001: Bootstrap Rust workspace, static musl CI, pod-todo member and release workflow

**Source:** Repository skeleton setup (2026-12-01)
**Category:** chore
**Milestone:** M0
**Priority:** P1
**Effort:** M
**Status:** open

## Problem

`PodUtils/podlog` holds only the skeleton documents and agent hooks. It
needs a Rust 2024 workspace, static musl CI, `podlog-todo` member crate,
`pod-manual` CLI shell and release/publish workflows (`crates-io =
false`).

## Premise

Read `PodUtils/podcrates:docs/design.md` on 2026-12-01. `PodUtils/podcrates`
`v0.86.0` provides `pod-todo`, `pod-manual`, `pod-lab`, `pod-gzip`,
`pod-tls`, `pod-proxy` and `pod-core`.

## Approach

1. Create a Rust 2024 Cargo workspace with `podlog-core`, `podlog-cli` and
   `podlog-todo` (wrapping `pod_todo::main()`), matching the toolchain and
   lint rules of `PodUtils/podcrates` `v0.86.0`.
2. Add CI checks for format, clippy, workspace tests, static musl ELF
   verification (`PT_INTERP` / `DT_NEEDED`), 500-line file cap, commit-msg
   and `cargo todo check`.
3. Add beta release workflow (`SHA256SUMS`, `SHA256SUMS.sigstore.json`,
   `ghcr.io/podutils/podlog`, POSIX installer) and dry-run `publish.yml`
   with `crates-io = false`.

## Prove

```sh
cargo fmt --all --check
cargo clippy --workspace --all-targets --all-features -- -D warnings
cargo test --workspace --all-features
cargo todo check
```

# T-002: Write podlog wire format, test vectors and design specification (GitHub #4)

**Source:** GitHub #4
**Category:** docs
**Milestone:** M0
**Priority:** P1
**Effort:** M
**Status:** open

## Problem

cfb ask A-X-10 (GitHub `#4`) requires a documented wire format with golden
test vectors, alongside the design rules from `#1`, `#2` and `#3`: raw
disk buffer format with format byte and enqueue timestamp, versioned
redaction metadata, record classes, batch frame header and length-oracle
documentation.

## Premise

Read GitHub `#1` to `#4` on 2026-12-01. No design document exists yet
(2026-12-01, T-002).

## Approach

1. Write the wire and storage specification under `docs/` combining the
   batch framing (`#1`), ingest/resume/redaction rules (`#2`), outbox
   classes (`#3`) and OTLP/JSONL transport contract (`#4`).
2. Add deterministic wire and disk-record test vectors checked by unit
   tests.

## Prove

```sh
pod-todo check
```

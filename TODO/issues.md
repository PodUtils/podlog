# Issues

Each GitHub issue of the record, with its kind and its entries. The State
starts with the state of the issue in the record: `open`, `closed` or
`deleted`; the sync workflow (`.github/workflows/issue-sync.yml`) makes
GitHub agree. `TODO/github.txt` lists the numbers. `TODO/RULES.md`,
section 4, gives the kinds and the rules.

| Issue | Kind | Subject | State | Entries |
| --- | --- | --- | --- | --- |
| #1 | report | satmux 8: podlog: batch framing with a codec tag, an only-if-smaller rule, a bounded inflate, and a drain threshold | open | T-005 |
| #2 | report | tailsplit 12: podlog design note: line-aligned resume points, redaction before the disk buffer, a bounded line buffer and a rotation rule | open | T-003 |
| #3 | report | airhand 6: design note: a bounded outbox with a class for each kind of record, latest-value slots for state, and an overflow rule chosen by the sender | open | T-004 |
| #4 | tracker | cfb asks: tracker for the 1 asks of cfb owned by podlog (from podcrates#35) | open | T-002, T-006 |

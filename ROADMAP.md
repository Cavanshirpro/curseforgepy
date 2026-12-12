# curseforgepy · roadmap

## Proposed delivery order

Use the linked checks to identify gaps first. If the current implementation already passes, record the evidence and skip the change. These proposals carry no release commitment.

1. Stabilize typed response fixtures across missing optional fields. [Checks 1.1 and 1.2](ARCHITECTURE.md#L15-L27)
2. Make interrupted updates recover without duplicate bytes. [Checks 2.1 and 2.2](ARCHITECTURE.md#L29-L41)
3. Validate pack destination isolation before switching an installed instance. [Checks 3.1 and 3.2](ARCHITECTURE.md#L43-L55)

## Verification plan

Baseline `fc8a12a7ed`. Read the [architecture preamble](ARCHITECTURE.md#system-boundary) and [agent rules](AGENTS.md). These proposed checks track evidence separately from feature delivery. Existing release plans and policies retain their priority.

Start with 1.1. Use its baseline for downstream comparisons. Within each group establish the normal case before the edge case. Record revision, environment, path, input and observed result beside each completed leaf. Keep partial work open and add child IDs without renumbering. Recheck parents after every change.

- [ ] 1.0 API compatibility — [contract](ARCHITECTURE.md#L15-L19)
  - [ ] 1.1 Decode a known response and compare typed fields with the fixture. [Evidence criteria](ARCHITECTURE.md#L21-L23)
  - [ ] 1.2 Omit optional metadata and check required fields remain usable. [Evidence criteria](ARCHITECTURE.md#L25-L27)

- [ ] 2.0 Transfer recovery — [contract](ARCHITECTURE.md#L29-L33)
  - [ ] 2.1 Resume a known prefix and compare the complete digest with a fresh copy. [Evidence criteria](ARCHITECTURE.md#L35-L37)
  - [ ] 2.2 Simulate a server ignoring a range and check the prefix is never duplicated. [Evidence criteria](ARCHITECTURE.md#L39-L41)

- [ ] 3.0 Installation scope — [contract](ARCHITECTURE.md#L43-L47)
  - [ ] 3.1 Install a synthetic pack into an empty temporary directory and compare its file list. [Evidence criteria](ARCHITECTURE.md#L49-L51)
  - [ ] 3.2 Reject an out-of-root manifest entry with no writes outside the fixture. [Evidence criteria](ARCHITECTURE.md#L53-L55)

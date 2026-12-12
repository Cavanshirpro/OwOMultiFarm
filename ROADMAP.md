# OwOMultiFarm · roadmap

## Proposed delivery order

Use the linked checks to identify gaps first. If the current implementation already passes, record the evidence and skip the change. These proposals carry no release commitment.

1. Document provenance and distribution rights for the existing files. [Checks 1.1 and 1.2](ARCHITECTURE.md#L15-L27)
2. Describe the observed data schema without inferring executable behavior. [Checks 2.1 and 2.2](ARCHITECTURE.md#L29-L41)
3. Recover matching source and a reproducible build before considering maintenance. [Checks 3.1 and 3.2](ARCHITECTURE.md#L43-L55)

## Verification plan

Baseline `baccc0bdd3`. Read the [architecture preamble](ARCHITECTURE.md#system-boundary) and [agent rules](AGENTS.md). These proposed checks track evidence separately from feature delivery. Existing release plans and policies retain their priority.

Start with 1.1. Use its baseline for downstream comparisons. Within each group establish the normal case before the edge case. Record revision, environment, path, input and observed result beside each completed leaf. Keep partial work open and add child IDs without renumbering. Recheck parents after every change.

- [ ] 1.0 Distribution inventory — [contract](ARCHITECTURE.md#L15-L19)
  - [ ] 1.1 Record filenames, sizes and digests of the tracked distribution. [Evidence criteria](ARCHITECTURE.md#L21-L23)
  - [ ] 1.2 Identify any README claim lacking matching build or test evidence. [Evidence criteria](ARCHITECTURE.md#L25-L27)

- [ ] 2.0 Static data — [contract](ARCHITECTURE.md#L29-L33)
  - [ ] 2.1 Parse a copy and document its observed structure and encoding. [Evidence criteria](ARCHITECTURE.md#L35-L37)
  - [ ] 2.2 Detect truncated JSON with an offline parser without changing the original. [Evidence criteria](ARCHITECTURE.md#L39-L41)

- [ ] 3.0 Source recovery — [contract](ARCHITECTURE.md#L43-L47)
  - [ ] 3.1 Identify a source revision and document the applicable license and compiler requirements. [Evidence criteria](ARCHITECTURE.md#L49-L51)
  - [ ] 3.2 Keep rebuild status unresolved if a source-to-binary match cannot be demonstrated. [Evidence criteria](ARCHITECTURE.md#L53-L55)

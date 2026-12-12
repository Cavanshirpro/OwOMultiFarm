# OwOMultiFarm · architecture

Inspected [baccc0bdd3](https://github.com/Cavanshirpro/OwOMultiFarm/commit/baccc0bdd3976f586f39fdefe924817d64a05558) on main. Read [agent rules](AGENTS.md) before editing. Use the IDs in the [roadmap](ROADMAP.md#verification-plan) to select the relevant section.

## System boundary

The tracked distribution contains a Windows executable, icons and animal data. No matching implementation source or build recipe was found in this revision. Runtime behavior cannot be established by static inventory.

**Local references** — [data/animals.json](data/animals.json).

**Verification entry point** — Use git ls-files and offline JSON parsing. Do not launch the executable or connect accounts.

Each section identifies the implementation or distribution surface and the behavior to preserve. The two checks are acceptance criteria. They do not certify the baseline.

## 1. Distribution inventory

[README.md](README.md) · [LICENSE](LICENSE)

Documentation describes intended behavior. A release identity needs separate provenance evidence.

### 1.1 Baseline

Record filenames, sizes and digests of the tracked distribution.

### 1.2 Boundary case

Identify any README claim lacking matching build or test evidence.

## 2. Static data

[data/animals.json](data/animals.json)

The JSON file can be assessed independently. How the binary consumes it remains unverified.

### 2.1 Baseline

Parse a copy and document its observed structure and encoding.

### 2.2 Boundary case

Detect truncated JSON with an offline parser without changing the original.

## 3. Source recovery

[README.md](README.md)

Reproducible maintenance depends on locating corresponding source and authorized build inputs.

### 3.1 Baseline

Identify a source revision and document the applicable license and compiler requirements.

### 3.2 Boundary case

Keep rebuild status unresolved if a source-to-binary match cannot be demonstrated.

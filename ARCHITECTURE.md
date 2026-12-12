# curseforgepy · architecture

Inspected [fc8a12a7ed](https://github.com/Cavanshirpro/curseforgepy/commit/fc8a12a7ed5392a3609aa32370b13839c797d27f) on main. Read [agent rules](AGENTS.md) before editing. Use the IDs in the [roadmap](ROADMAP.md#verification-plan) to select the relevant section.

## System boundary

The Python client maps CurseForge responses into typed data. Download helpers handle transfers. The installer interprets pack contents and resolves local destinations.

**Local references** — [pyproject.toml](pyproject.toml).

**Verification entry point** — Build the package and use mocked HTTP responses, temporary paths and synthetic archives for all checks.

Each section identifies the implementation or distribution surface and the behavior to preserve. The two checks are acceptance criteria. They do not certify the baseline.

## 1. API compatibility

[src/curseforgepy/client.py](src/curseforgepy/client.py) · [src/curseforgepy/types_models.py](src/curseforgepy/types_models.py)

Public client return types must preserve identifiers and optional metadata.

### 1.1 Baseline

Decode a known response and compare typed fields with the fixture.

### 1.2 Boundary case

Omit optional metadata and check required fields remain usable.

## 2. Transfer recovery

[src/curseforgepy/download.py](src/curseforgepy/download.py)

Resume logic must distinguish a partial response from a replacement file.

### 2.1 Baseline

Resume a known prefix and compare the complete digest with a fresh copy.

### 2.2 Boundary case

Simulate a server ignoring a range and check the prefix is never duplicated.

## 3. Installation scope

[src/curseforgepy/installer.py](src/curseforgepy/installer.py) · [src/curseforgepy/paths.py](src/curseforgepy/paths.py)

Installation paths must stay inside the selected instance.

### 3.1 Baseline

Install a synthetic pack into an empty temporary directory and compare its file list.

### 3.2 Boundary case

Reject an out-of-root manifest entry with no writes outside the fixture.

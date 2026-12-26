# Knowledge Graph Engine — Operations and Maintenance Runbook

- Status: Proposed runbook; commands remain unverified until implementation
- Initial operating mode: local CLI/library; no hosted service assumed

## 1. Supported operating model

The first target is a local process that reads explicitly supplied input files and writes query results. It has no daemon, network listener, background worker, or persistent database by default.

## 2. Prerequisites and installation

Pin the Clojure CLI/JDK versions and supported operating systems when G0/G1 confirms them. Provide a lock/pin strategy for dependencies. Installation must be tested from a clean user environment. Do not document guessed version numbers or claim cross-platform support before CI evidence exists.

## 3. Configuration

All resource and input limits must have safe defaults and explicit override rules:
- maximum input bytes and record/line bytes;
- maximum records per import batch;
- maximum query patterns/joins;
- maximum traversal depth, visited nodes, results, and elapsed time;
- maximum output bytes.

Configuration precedence: CLI flags over project config over safe built-in defaults. Reject invalid or contradictory settings. Never load executable configuration.

## 4. Operational commands (target interface, not yet executable)

- `kg validate <input>` — validate format and semantics without publishing a graph.
- `kg import <input> --out <graph-file>` — import using a versioned interchange representation if persistence is approved.
- `kg query <graph> --query <query-file>` — execute a bounded query.
- `kg inspect <result>` — inspect result metadata/provenance.
- `kg export <graph> --format jsonl` — export documented interchange data.

Exact syntax, graph serialization, and command availability are implementation decisions. Do not treat this list as a working CLI until tests verify it.

## 5. Logging and diagnostics

Default output should be concise and machine-readable where requested. Diagnostics include engine version, input identifier, record number, stable error code, and safe context. Never log full sensitive source rows, credentials, or unrestricted provenance. Debug mode must not disable resource limits.

## 6. Failure handling

| Failure | Expected response |
|---|---|
| Invalid encoding/record | Reject with source location and stable code |
| Limit exceeded | Explicit incomplete/rejected status; never imply full success |
| Conflicting assertions | Apply documented policy or report conflict |
| Disk full/permission denied | Non-zero exit; preserve prior valid output |
| Interrupted import/export | Leave no corrupt final artifact; use temporary file + atomic rename where supported |
| Internal defect | Safe error message; diagnostic details only in controlled debug logs |

## 7. Backup, recovery, rollback

If graph state is purely in memory, recovery is re-import from versioned source data. If a serialized graph artifact is introduced, document its schema version, checksum, atomic write, backup, compatibility, and restore procedure before release. Preserve the last known-good artifact during replacement. Do not introduce database backup procedures for a system that has no database.

## 8. Upgrade and compatibility

Version the interchange format and public API separately from the executable. Define backward/forward compatibility, deprecation period, and migration tooling before stable release. Test upgrades from at least the previous supported artifact format. Roll back by restoring the prior executable and known-good data artifact.

## 9. Security checklist

- Input paths are explicit; output paths cannot escape an allowed destination through traversal.
- Files are opened with least privilege; temporary artifacts use restrictive permissions.
- Input and output sizes are bounded.
- No remote URL fetch, arbitrary code execution, or dynamic plugin loading.
- Provenance and diagnostics redact sensitive fields.
- Dependencies and licenses are reviewed for each release.

## 10. Troubleshooting

Capture command, engine version, commit, OS/JDK, input hash (not sensitive content), query ID, configured limits, exit code, and sanitized diagnostics. Reproduce with the smallest permitted fixture. Do not ask users to upload confidential datasets; create a minimized synthetic reproduction where possible.

## 11. Operational readiness checklist

- [ ] Clean install/build and every documented command tested.
- [ ] Safe defaults and all limits verified.
- [ ] Interrupted writes and failure recovery tested.
- [ ] Upgrade/rollback tested on versioned artifacts.
- [ ] Sensitive provenance redaction verified.
- [ ] Release artifacts checksummed and attributable to a commit.

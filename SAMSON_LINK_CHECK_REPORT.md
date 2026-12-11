# SAMSON GLOBAL — LINK CHECK REPORT

**Checked UTC:** 2026-12-11 19:36  
**Public repository:** AVAILABLE  
**Source snapshot SHA-256:** `fbcf104f79f3a1c236ebbc78f8ba4e3f8ec1225b18b982be1808a6fb89caaada`

## Public subscription links

| Resource | Result | Verification |
|---|---|---|
| `SAMSON_ONEOK.txt` | AVAILABLE | Raw endpoint returned the published content; 260 URI lines |
| `SAMSON_ONEOK_BACKUP.txt` | AVAILABLE | Raw endpoint returned the published content; SHA matches the primary file |
| `SAMSON_WORKING_ALL.txt` | AVAILABLE | Raw endpoint returned the published content; 260 URI lines |
| `STATUS.json` | AVAILABLE | Public repository file retrieved; build timestamp 2026-12-11 19:35 UTC |

All three subscription files were retrieved from the public RAW endpoints and compared with their repository contents. No duplicate connection URIs were found in the 260-line lists.

## Source freshness

The source manifest records **8/8 source files as UPDATED** in the latest recorded source-refresh cycle (`checked_utc: 2026-12-11T10:15:44Z`). The current test reports reference the same source snapshot SHA-256 shown above.

## OneOk subscription checks

- UTF-8 text, one share URI per line.
- Supported protocols in this list: VLESS, VMess, Hysteria2, Trojan.
- All entries passed URI-format validation in the publisher.
- Per-protocol labels are sequential; original connection parameters are preserved.
- One duplicate connection was removed from the 261 WORKING test digests, leaving 260 unique connections.
- Private PERSONAL files and paths are not present in the public repository.

**Limitation:** Import was not executed inside the OneOk iPhone app. Format and protocol compatibility were checked; real-device import remains unverified.

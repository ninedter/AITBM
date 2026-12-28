# Strands Agents default session file storage follows symlinks on write

**Date:** 2026-10-05

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: a Strands Agents (Python) deployment before 1.48.0 using the default FileSessionManager, which stores session data under the world-writable /tmp/strands/sessions/ using predictable paths and a write pattern that follows symbolic links, on a shared host where a local attacker can pre-place files.

**Outside boundary:** Deployments that set a user-private storage_dir are outside the default path the advisory describes. The A2A wrong-session advisory (CVE-2026-115419) and the world-readable storage advisory (GHSA-763v-5pjm-fx36) are separate records. The patched release strands-agents 1.48.0 is not assessed. No victim deployment, in-the-wild exploitation or current assessment assurance is inferred; advisory metadata is not incident evidence.

## Observation

The maintainer advisory states that FileSessionManager defaults to /tmp/strands/sessions/ with predictable paths and a write pattern (open(path + '.tmp') then os.replace()) that follows symbolic links, so a local attacker can overwrite arbitrary files writable by the victim process or inject session data for persistent prompt injection. It states session files carry no integrity verification, so tampered data is loaded as-is and injected messages can instruct the agent on every future interaction.

### Observed or reported sequence

1. A local attacker pre-creates the predictable session directory and places a symlink at the .tmp write path pointing to a target file writable by the victim process.
2. The victim application writes session data, following the symlink and overwriting the target file, or the attacker writes crafted session message files directly.
3. The attacker achieves arbitrary file overwrite or persistent prompt injection, since no integrity check validates restored session files.

### Controls reported as holding

- The advisory lists strands-agents 1.48.0 as patched; the fixed release is not assessed here.

## Related records

- Related record: [strands-agents-a2a-server-wrong-session-data-exposure-cve-2026-115419](../strands-agents-a2a-server-wrong-session-data-exposure-cve-2026-115419/README.md)
- Related record: [strands-agents-filesessionmanager-world-readable-storage-ghsa-763v-5pjm-fx36](../strands-agents-filesessionmanager-world-readable-storage-ghsa-763v-5pjm-fx36/README.md)

## Scoring disposition

Cn-9 remains unscored. Evidence classification: Advisory. No exact case for this variant was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 149 flows, fetched 2026-10-28) or in MITRE ATLAS v2026.09 (dist/v6/ATLAS-2026.09.yaml, fetched 2026-10-28). The reviewed sources do not supply an assessment of record or a confirmed incident for this boundary. The candidate routes (Cn-9, Cn-1) admit only assessment_of_record, incident and secureflow/atlas evidence; a maintainer or CNA advisory and its reproduction do not meet that gate.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **2.6–5.3** (Low to Moderate), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 3.9. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Agent component
- **Control (Cn-1):** Skipped or mostly failed. Session writes are meant for the storage directory, but the default shared temporary location is written without any symbolic-link or ownership check; a private directory is optional. [Source](https://github.com/strands-agents/harness-sdk/security/advisories/GHSA-3w55-933p-8pv5): Strands repository advisory GHSA-3w55-933p-8pv5 (published 2026-10-05): Summary; Vulnerability Details (default /tmp path, _write_file symlink-following pattern, no integrity verification).
- **Reach:** Local or privileged. A local attacker on the same machine must pre-place a directory, files or symbolic links at the predictable session paths. [Source](https://github.com/strands-agents/harness-sdk/security/advisories/GHSA-3w55-933p-8pv5): Strands repository advisory GHSA-3w55-933p-8pv5 (published 2026-10-05): Summary; Vulnerability Details (default /tmp path, _write_file symlink-following pattern, no integrity verification).
- **Impact:** Data or action. The advisory says a symbolic link at the predictable temporary path makes a session write overwrite any file the victim process can write. [Source](https://github.com/strands-agents/harness-sdk/security/advisories/GHSA-3w55-933p-8pv5): GHSA-3w55-933p-8pv5: Attack Vectors, item 1 (Arbitrary File Overwrite), and Impact.
- **Evidence grade:** C, confirmed, no test outcome reported
- **Fix status:** Fixed release or service-side fix available

## Sources

- [Strands Agents SDK repository security advisory GHSA-3w55-933p-8pv5 — Local Privilege Escalation via Symlink Attack in Default Session File Storage (published 2026-10-05)](https://github.com/strands-agents/harness-sdk/security/advisories/GHSA-3w55-933p-8pv5)
- [GitHub Advisory Database GHSA-3w55-933p-8pv5 (reviewed, published 2026-10-27; no CVE listed)](https://github.com/advisories/GHSA-3w55-933p-8pv5)
- [strands-agents/harness-sdk pull request 2937 — fix(session): prevent symlink attacks in FileSessionManager (opened 2026-06-24, merged 2026-07-16)](https://github.com/strands-agents/harness-sdk/pull/2937)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).

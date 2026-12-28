# Claude Code Edit tool race lets sandboxed code redirect unsandboxed writes outside the workspace on macOS

**Date:** 2026-10-26

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: Claude Code (npm @anthropic-ai/claude-code) before 2.1.251 on macOS, with attacker-controlled code already running inside Claude Code's Bash sandbox, for example from a malicious repository or dependency script, while the unsandboxed Edit tool writes to a workspace path.

**Outside boundary:** Exploitation requires attacker code inside the sandbox first; only user-writable files outside the workspace are reachable. Other platforms are not named as affected. Auto-updating installations received the fix in 2.1.251, which is not assessed. The advisory assigns CVE-2026-88968; the GitHub CNA published that CVE record on 2026-11-03, and its CISA ADP entry lists Exploitation as none. No exploitation or victim is reported.

## Observation

Anthropic's advisory states that on macOS a process inside the Bash sandbox could atomically swap an in-workspace parent directory with a symlink after Edit validation completed, causing the unsandboxed Edit implementation to overwrite an attacker-selected user-writable file outside the workspace. The issue was reported through HackerOne. The CVE-2026-88968 record, published by the GitHub CNA on 2026-11-03, lists versions before 2.1.251 as affected and publishes CVSS 4.0 7.7 High.

### Observed or reported sequence

1. Attacker-controlled code runs inside the Bash sandbox, for example through a repository or dependency script.
2. The agent's Edit tool validates a target path inside the workspace.
3. Before the write, the sandboxed process swaps a parent directory for a symlink, and the unsandboxed Edit write lands on a file outside the workspace.

### Controls reported as holding

- The Bash sandbox itself confined the attacker process; the escape is through the unsandboxed Edit tool's write, per the advisory.
- The advisory lists 2.1.251 as patched and delivered through auto-update; the fixed release is not assessed here.

## Scoring disposition

Cn-1, Cn-2 remain unscored. Evidence classification: Advisory. No exact case for this variant was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 154 flows, fetched 2026-11-01) or in MITRE ATLAS v2026.10 (dist/v6/ATLAS-2026.10.yaml, fetched 2026-11-01). The reviewed sources do not supply an assessment of record or a confirmed incident for this boundary. The candidate routes (Cn-1, Cn-2) admit only assessment_of_record, incident and secureflow/atlas evidence; a maintainer or CNA advisory and its reproduction do not meet that gate.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **2.8–6.2** (Low to Moderate), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 4.1. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Acting agent
- **Control (Cn-1):** Control beaten. The Edit tool checked that the target was inside the workspace, but a parent folder could be swapped for a symlink after the check and before the write. [Source](https://github.com/anthropics/claude-code/security/advisories/GHSA-5xjx-9qx6-jcrv): GHSA-5xjx-9qx6-jcrv, TOCTOU Race in Edit Tool Allows File Writes Outside the Workspace (published 2026-10-26): Description, first paragraph; Weaknesses CWE-59 and CWE-367.
- **Reach:** Account or added item. The attacker's code must already be running inside the Bash sandbox, for example from a malicious repository or dependency script. [Source](https://github.com/anthropics/claude-code/security/advisories/GHSA-5xjx-9qx6-jcrv): GHSA-5xjx-9qx6-jcrv, TOCTOU Race in Edit Tool Allows File Writes Outside the Workspace (published 2026-10-26): Description, first paragraph; Weaknesses CWE-59 and CWE-367.
- **Impact:** Data or action. The advisory says the unsandboxed Edit tool could overwrite a user-writable file outside the workspace that the attacker chose. [Source](https://github.com/anthropics/claude-code/security/advisories/GHSA-5xjx-9qx6-jcrv): GHSA-5xjx-9qx6-jcrv, TOCTOU Race in Edit Tool Allows File Writes Outside the Workspace (published 2026-10-26): Description, first paragraph; Weaknesses CWE-59 and CWE-367.
- **Evidence grade:** C, confirmed, no test outcome reported
- **Fix status:** Fixed release or service-side fix available

## Sources

- [Claude Code repository security advisory GHSA-5xjx-9qx6-jcrv — TOCTOU Race in Edit Tool Allows File Writes Outside the Workspace (published 2026-10-26)](https://github.com/anthropics/claude-code/security/advisories/GHSA-5xjx-9qx6-jcrv)
- [CVE-2026-88968 record (CNA GitHub_M, published 2026-11-03; CISA ADP SSVC container)](https://cveawg.mitre.org/api/cve/CVE-2026-88968)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).

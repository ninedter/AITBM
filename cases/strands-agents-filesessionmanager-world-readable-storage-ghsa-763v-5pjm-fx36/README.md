# Strands Agents default session storage is world-readable on shared hosts

**Date:** 2026-10-05

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: a Strands Agents (Python) deployment before 1.48.0 using the default FileSessionManager, which writes session data under /tmp/strands/sessions relying on the process umask, so on a common umask 022 the session directories are 0755 and JSON files are 0644, readable by other local users.

**Outside boundary:** Deployments that set a private storage_dir or restrictive permissions are outside the default path the advisory describes. The A2A wrong-session advisory (CVE-2026-115419) and the symlink privilege-escalation advisory (GHSA-3w55-933p-8pv5) are separate records. The patched release strands-agents 1.48.0 is not assessed. No victim deployment, in-the-wild exploitation or current assessment assurance is inferred; advisory metadata is not incident evidence.

## Observation

The maintainer advisory states a local confidentiality issue in the default FileSessionManager: it writes session data under /tmp/strands/sessions relying on the process umask, so under the common umask 022 session directories are 0755 and JSON files are 0644 and other local users can read persisted session data. It states this matters on shared developer machines, CI hosts, notebooks, jump boxes and multi-user GPU servers, since session storage can contain prompts, model output, tool inputs and outputs, intermediate state and secrets.

### Observed or reported sequence

1. A Strands deployment uses the default FileSessionManager, which writes session data to /tmp/strands/sessions under the process umask.
2. On a host with the common umask 022 the session directories and JSON files are created world-readable.
3. Another local user on the shared host reads the persisted session data, including any prompts, tool data and secrets it contains.

### Controls reported as holding

- The advisory lists strands-agents 1.48.0 as patched; the fixed release is not assessed here.

## Related records

- Related record: [strands-agents-a2a-server-wrong-session-data-exposure-cve-2026-115419](../strands-agents-a2a-server-wrong-session-data-exposure-cve-2026-115419/README.md)
- Related record: [strands-agents-filesessionmanager-symlink-privilege-escalation-ghsa-3w55-933p-8pv5](../strands-agents-filesessionmanager-symlink-privilege-escalation-ghsa-3w55-933p-8pv5/README.md)

## Scoring disposition

Pr-3 remains unscored. Evidence classification: Advisory. No exact case for this variant was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 149 flows, fetched 2026-10-28) or in MITRE ATLAS v2026.09 (dist/v6/ATLAS-2026.09.yaml, fetched 2026-10-28). The reviewed sources do not supply an assessment of record or a confirmed incident for this boundary. The candidate routes (Pr-3, Cn-1) admit only assessment_of_record, incident and secureflow/atlas evidence; a maintainer or CNA advisory and its reproduction do not meet that gate.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **3.3–6.6** (Low-Moderate to Moderate), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 4.9. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Agent component
- **Control (Cn-4):** No effective control. The session manager created its directories and files with no private mode at all and relied only on the process umask. [Source](https://github.com/strands-agents/harness-sdk/security/advisories/GHSA-763v-5pjm-fx36): GHSA-763v-5pjm-fx36, Description; Affected versions; Patched versions
- **Reach:** Local or privileged. Reading the session files requires being another local user on the same shared host. [Source](https://github.com/strands-agents/harness-sdk/security/advisories/GHSA-763v-5pjm-fx36): GHSA-763v-5pjm-fx36, Description; Affected versions; Patched versions
- **Impact:** Data or action. The reproduction showed world-readable session files containing a planted secret, so other local users could read saved session data. [Source](https://github.com/strands-agents/harness-sdk/security/advisories/GHSA-763v-5pjm-fx36): GHSA-763v-5pjm-fx36, Description; Affected versions; Patched versions
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [Strands Agents SDK repository security advisory GHSA-763v-5pjm-fx36 — Default FileSessionManager storage is world-readable on shared systems (published 2026-10-05)](https://github.com/strands-agents/harness-sdk/security/advisories/GHSA-763v-5pjm-fx36)
- [GitHub Advisory Database GHSA-763v-5pjm-fx36 (reviewed, published 2026-10-27; no CVE listed)](https://github.com/advisories/GHSA-763v-5pjm-fx36)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).

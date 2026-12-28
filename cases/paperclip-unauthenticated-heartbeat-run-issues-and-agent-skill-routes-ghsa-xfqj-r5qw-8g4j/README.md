# Paperclip before 2026.416.0 answered unauthenticated requests for the issues tied to an agent run and for its agents' full operating instructions, even in authenticated mode

**Date:** 2026-04-16

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: the Paperclip server in authenticated deployment mode before 2026.416.0, reachable over the network, with GET /api/heartbeat-runs/:runId/issues and the GET /api/skills/available, /api/skills/index and /api/skills/:skillName routes answering without a session, account or API key. The health response shown in the advisory reports version 2026.403.0.

**Outside boundary:** The same advisory reports unauthenticated creation of command-line login challenges and deployment details in the health response; these are conventional account and configuration features and are not assessed here. The chain from self-registration to command execution (GHSA-68qg-g8mg-6pr7) and the DNS rebinding path in local mode (GHSA-x8hx-rhr2-9rf7) are separate advisories. The skill documents are part of an open-source project, so their main exposure is a map of the agent API of a given instance. No exploitation or victim is reported.

## Observation

The Paperclip advisory GHSA-xfqj-r5qw-8g4j (published 2026-04-16, CWE-306) states that several API endpoints in authenticated mode responded to requests with no account, session or API key. GET /api/heartbeat-runs/:runId/issues lacked the company access check that every other route in the same file made; the reporter's request with a placeholder identifier returned HTTP 200 and an empty list, and the advisory states that a caller with a valid run identifier could read the issue data. The skill routes returned the list of skills and the complete agent heartbeat procedure, including API endpoints, how agents authenticate, the coordination protocol and the agent creation workflow. In the v2026.403.0 source, the run-issues service returns each issue's identifier, title, status and priority. The advisory lists 2026.416.0 as patched; in that release's source the run-issues route requires an authenticated caller with access to the company that owns the run, and the skill routes require authentication. Oasis Security, whose researcher reported the issue, described it on 2026-08-05 as one of three Paperclip vulnerabilities and attributed it to authorization being opt-in for each route.

### Observed or reported sequence

1. A caller with network access to a Paperclip server in authenticated mode sends requests without a session or API key.
2. The skill routes return the agents' operating procedure and a description of the API and its authentication.
3. With a valid run identifier obtained elsewhere, such as from logs or shared links, the caller requests the issues tied to that agent run and receives them.

### Controls reported as holding

- None observed on the two assessed route groups. The run-issues request returns data only for a valid run identifier, which the advisory says an attacker would have to obtain; the other routes in the same file already made the company access check.

## Related records

- Related record: [paperclip-self-registered-user-self-approved-key-company-import-agent-runs-server-command-cve-2026-41679](../paperclip-self-registered-user-self-approved-key-company-import-agent-runs-server-command-cve-2026-41679/README.md)
- Related record: [paperclip-execution-workspace-cleanup-command-injection-cve-2026-119713](../paperclip-execution-workspace-cleanup-command-injection-cve-2026-119713/README.md)
- Related record: [paperclip-agent-writable-provision-command-and-workspace-runtime-config-server-command-execution-cve-2026-41208](../paperclip-agent-writable-provision-command-and-workspace-runtime-config-server-command-execution-cve-2026-41208/README.md)
- Related record: [paperclip-agent-set-instructions-file-path-arbitrary-host-file-read-ghsa-3pw3-v88x-xj24](../paperclip-agent-set-instructions-file-path-arbitrary-host-file-read-ghsa-3pw3-v88x-xj24/README.md)
- Related record: [paperclip-codex-local-agent-used-operators-chatgpt-gmail-connector-sent-real-email-ghsa-gqqj-85qm-8qhf](../paperclip-codex-local-agent-used-operators-chatgpt-gmail-connector-sent-real-email-ghsa-gqqj-85qm-8qhf/README.md)

## Scoring disposition

Cn-5 and Cn-1 remain unscored. Evidence classification: Advisory. The Paperclip repository advisory GHSA-xfqj-r5qw-8g4j (published 2026-04-16, severity High, no CVE) states that several API routes had no authentication in authenticated mode. Two of them belong to the agent path: GET /api/heartbeat-runs/:runId/issues returns the issues tied to an agent's heartbeat run to anyone who knows the run identifier, and the /api/skills routes return the skill documents that tell Paperclip's agents how to work, including the full heartbeat procedure. The case is in scope because the missing check exposes agent run data and agent instructions to a caller who is not authorised. The reporter's published run-data request used a placeholder identifier and returned an empty list, so no other party's data was read. The boundary is routed to Cn-5 (unauthenticated calls to an agent platform) and Cn-1 (access outside the caller's data boundary), as candidates only. No exact case was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (data/briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) for the terms Paperclip, heartbeat-runs and GHSA-xfqj-r5qw-8g4j; the only Paperclip case there concerns look-alike skills on skills.sh, a different case. That search is a dated negative, not universal absence. Cn-5 and Cn-1 admit only assessment_of_record, incident and secureflow/atlas evidence; an advisory with the reporter's own requests does not meet that gate.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **4.6–9.2** (Low-Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 6.9. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Agent component
- **Control (Cn-5):** Skipped or mostly failed. The run-issues route lacked the company access check that every other endpoint in the same file calls, and the skill routes required no authentication. [Source](https://github.com/paperclipai/paperclip/security/advisories/GHSA-xfqj-r5qw-8g4j): Steps to Reproduce, items 1 and 3
- **Reach:** Anyone. The endpoints answered fully unauthenticated network requests, with no account, session or API key. [Source](https://github.com/paperclipai/paperclip/security/advisories/GHSA-xfqj-r5qw-8g4j): Summary
- **Impact:** Data or action. Issue data for an agent run is returned to anyone holding a valid run identifier, and full agent instructions are returned without credentials. [Source](https://github.com/paperclipai/paperclip/security/advisories/GHSA-xfqj-r5qw-8g4j): Steps to Reproduce, items 1 and 3; Impact, 'Data exposure'
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [paperclipai/paperclip repository security advisory GHSA-xfqj-r5qw-8g4j — Unauthenticated Access to Multiple API Endpoints in Authenticated Mode (published 2026-04-16)](https://github.com/paperclipai/paperclip/security/advisories/GHSA-xfqj-r5qw-8g4j)
- [GitHub Advisory Database GHSA-xfqj-r5qw-8g4j (reviewed 2026-04-16; @paperclipai/server \< 2026.416.0)](https://github.com/advisories/GHSA-xfqj-r5qw-8g4j)
- [Oasis Security — Breaking the Paperclip: When Agent Configuration Becomes a Vulnerability (Sagi Layani, published 2026-08-05)](https://www.oasis.security/blog/paperclip-agent-vulnerabilities)
- [paperclipai/paperclip source at v2026.403.0 — server/src/services/activity.ts (fields returned for a run's issues)](https://github.com/paperclipai/paperclip/blob/v2026.403.0/server/src/services/activity.ts)
- [paperclipai/paperclip source at v2026.416.0 — server/src/routes/activity.ts (authentication and company check on the run-issues route)](https://github.com/paperclipai/paperclip/blob/v2026.416.0/server/src/routes/activity.ts)
- [paperclipai/paperclip source at v2026.416.0 — server/src/routes/access.ts (authentication on the skill routes)](https://github.com/paperclipai/paperclip/blob/v2026.416.0/server/src/routes/access.ts)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).

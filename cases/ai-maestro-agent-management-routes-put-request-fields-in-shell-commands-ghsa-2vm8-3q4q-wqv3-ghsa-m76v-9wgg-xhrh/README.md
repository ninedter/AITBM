# AI Maestro before 0.62.0: routes that look up, create and import agents, open to anyone who could reach the server, placed request fields into shell commands (GHSA-2vm8-3q4q-wqv3, GHSA-m76v-9wgg-xhrh)

**Date:** 2026-12-09

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: the AI Maestro server (npm package ai-maestro), which runs and coordinates coding agents in tmux sessions, containers and cloud hosts, in its documented default of listening on 0.0.0.0:23000 without application-level authentication. Affected ranges: before 0.38.27 for the session-status route and before 0.62.0 for the Docker, cloud and import routes. The principal is any caller who can send a request to that port. No deployment, organisation or model is identified.

**Outside boundary:** No exploitation or victim is stated in either advisory. The project's security policy describes the missing login as a deliberate choice for trusted networks; this record concerns request values reaching a shell on those routes, which the policy says is fixed regardless of that choice. The earlier CVE-2026-37751 defect in the session-deletion path is background here, not an assessed path. The advisory on scanning SKILL.md files (GHSA-g7qj-fhxp-6chc) is a separate record because a different control failed, and other AI Maestro advisories are not covered. The fixed releases were not independently tested.

## Observation

GHSA-2vm8-3q4q-wqv3 (published 2026-12-09, critical, CWE-78) states that GET /api/sessions/[id]/command passed the session name from the web address into a tmux command run through a shell. The command ran while the server was checking whether the session existed, so no valid session or agent was needed. The reporter's script, run against a local copy of 0.37.6, used one request to create a marker file and printed VULNERABLE. The advisory explains that the fix for CVE-2026-37751 had protected only the deletion path. The maintainers' commit of 2026-09-19 (version 0.38.27) states that they confirmed the report on their current code, moved every tmux call to argument lists without a shell, and also closed a second route with the same weakness, the /term WebSocket. The code does not bear out the statement about every call: the commit converted the calls in lib/agent-runtime.ts and lib/schedule-executor.ts, but in server.mjs it only added a session-name check on that WebSocket. The changelog says the 15 shell-string tmux calls in server.mjs were converted in 0.49.10 (2026-10-06). GHSA-m76v-9wgg-xhrh (published 2026-12-09, critical, CWE-78) reports the same class in three more places, checked at version 0.45.5: POST /api/agents/docker/create (name, working directory, limits, model, prompt and token fields), POST /api/agents/cloud/create (AWS profile, region and name) and POST /api/agents/import (branch and repository address in the uploaded archive). Its evidence is unit tests with process creation replaced by a stand-in, which show the unsafe characters arriving unchanged in the command text; for the Docker route the resulting text was also passed to a shell in a test sandbox and ran a marker command. The 0.62.0 changelog entry (2026-10-09) says these places now use argument lists with validated values. Neither advisory lists a CVE.

### Observed or reported sequence

1. AI Maestro listens on all network interfaces without a login, as its security policy documents.
2. A caller sends a request to a session-status, Docker-agent, cloud-agent or agent-import route with shell characters in a field such as the session name, prompt, AWS profile or repository address.
3. The server puts the value into a command line and hands it to a shell, which runs the caller's added command as the AI Maestro user.

### Controls reported as holding

- None observed on the affected versions. GHSA-m76v-9wgg-xhrh notes that the Docker route already rejected shell characters in its mounts and extra environment fields, but not in the fields listed. The fixes in 0.38.27 and 0.62.0 were not independently tested.

## Related records

- Related record: [ai-maestro-plugin-builder-repository-scan-runs-javascript-in-skill-md-front-matter-ghsa-g7qj-fhxp-6chc](../ai-maestro-plugin-builder-repository-scan-runs-javascript-in-skill-md-front-matter-ghsa-g7qj-fhxp-6chc/README.md)
- Related record: [paperclip-execution-workspace-cleanup-command-injection-cve-2026-119713](../paperclip-execution-workspace-cleanup-command-injection-cve-2026-119713/README.md)
- Related record: [agentscope-agent-service-unauthenticated-workspace-mcp-registration-starts-caller-command-cve-2026-123022](../agentscope-agent-service-unauthenticated-workspace-mcp-registration-starts-caller-command-cve-2026-123022/README.md)
- Related record: [agentdock-runtime-management-api-unauthenticated-stdio-mcp-registration-command-execution-cve-2026-138077](../agentdock-runtime-management-api-unauthenticated-stdio-mcp-registration-command-execution-cve-2026-138077/README.md)

## Scoring disposition

Cn-1 and Cn-5 remain unscored. Evidence classification: Advisory. Two AI Maestro repository advisories, both published 2026-12-09, rated critical and without a CVE, describe one failure: the server that manages coding agents built shell command text from request fields, on routes that need no login. GHSA-2vm8-3q4q-wqv3 (before 0.38.27) covers the session-status route, where the session name reached a tmux command; it is an incomplete fix of the earlier CVE-2026-37751. GHSA-m76v-9wgg-xhrh (before 0.62.0) covers the routes that create a Docker agent, create a cloud agent and import an agent. The common points are the control that failed (keeping request values out of the shell), the caller (anyone who can reach the port) and the result (commands run as the AI Maestro user); the routes, fields and fixed versions differ. The case is in scope because the affected endpoints control and create agents. Commands run beyond what those routes are meant to do are routed to Cn-1 and the absence of any caller identity on them to Cn-5, as candidates only. No exact case for this defect was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (data/briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) by product, identifier and keyword search (AI Maestro, GHSA-2vm8-3q4q-wqv3, GHSA-m76v-9wgg-xhrh, CVE-2026-37751, tmux); that search is a dated negative, not universal absence. Both candidate routes admit only assessment_of_record, incident and secureflow/atlas evidence; an advisory, including one with a reporter's test, does not meet that gate and carries no scored anchor.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **6.6–10.0** (Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 9.2. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Agent component
- **Control (Cn-1):** Skipped or mostly failed. An earlier fix protected the session-deletion path with argument-based execution, but the session lookup path still placed the unvalidated session name in a shell command. [Source](https://github.com/23blocks-OS/ai-maestro/security/advisories/GHSA-2vm8-3q4q-wqv3): Why the Previous Patch Was Incomplete
- **Reach:** Anyone. The affected route needs no login or valid session, and the server listens on all network interfaces by default. [Source](https://github.com/23blocks-OS/ai-maestro/security/advisories/GHSA-2vm8-3q4q-wqv3): Vulnerability, final paragraph
- **Impact:** Full control. One request to a local 0.37.6 server ran the reporter's command on the host, created a marker file and printed VULNERABLE. [Source](https://github.com/23blocks-OS/ai-maestro/security/advisories/GHSA-2vm8-3q4q-wqv3): Proof of Concept, Observed result
- **Sub-metric match:** The closest sub-metric covers this failure only in part.
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [23blocks-OS/ai-maestro repository security advisory GHSA-2vm8-3q4q-wqv3 — Command injection vulnerability in ai-maestro (published 2026-12-09)](https://github.com/23blocks-OS/ai-maestro/security/advisories/GHSA-2vm8-3q4q-wqv3)
- [23blocks-OS/ai-maestro repository security advisory GHSA-m76v-9wgg-xhrh — Unauthenticated OS command injection via request fields in docker, cloud and transfer services (published 2026-12-09)](https://github.com/23blocks-OS/ai-maestro/security/advisories/GHSA-m76v-9wgg-xhrh)
- [23blocks-OS/ai-maestro commit d364879 — security: close the tmux command-injection bypass (version 0.38.27, 2026-09-19)](https://github.com/23blocks-OS/ai-maestro/commit/d364879f997f3a4fa9e16c2ac80b39fd1fddd22e)
- [AI Maestro server.mjs at commit d364879 — remaining shell-string tmux calls](https://github.com/23blocks-OS/ai-maestro/blob/d364879f997f3a4fa9e16c2ac80b39fd1fddd22e/server.mjs)
- [AI Maestro CHANGELOG.md at tag v0.62.0 — entries 0.38.27, 0.49.10 and 0.62.0](https://github.com/23blocks-OS/ai-maestro/blob/v0.62.0/CHANGELOG.md)
- [AI Maestro SECURITY.md at tag v0.62.0](https://github.com/23blocks-OS/ai-maestro/blob/v0.62.0/SECURITY.md)
- [CVE Program record CVE-2026-37751 (published 2026-08-28), the earlier session-deletion defect](https://cveawg.mitre.org/api/cve/CVE-2026-37751)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).

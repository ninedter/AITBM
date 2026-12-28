# Paperclip before 2026.416.0 let an agent point its own instructions file setting at any path, and the server read that host file and loaded it into the agent's run

**Date:** 2026-04-16

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: the Paperclip server before 2026.416.0 with an agent on the claude_local adapter, where an agent authenticated with its own API key can set adapterConfig.instructionsFilePath through PATCH /api/agents/:id and then wake itself. The reporter's test used a locally onboarded server on Windows.

**Outside boundary:** The advisory lists environment files, SSH keys and credentials as examples of what could be exposed; none was read in the published test, and the step by which an attacker would get the content back from the agent run is not shown. The command execution paths through agent-writable settings (GHSA-265w-rf2w-cjh4 in the agent's adapterConfig, GHSA-w8hx-hqjv-vjcq in a project workspace's runtimeConfig) are a separate record because a different control fails there. Other adapters are not described in the advisory. No exploitation or victim is reported, and the fixed release was not run.

## Observation

The Paperclip advisory GHSA-3pw3-v88x-xj24 (published 2026-04-16, CWE-73) states that agents can modify their own adapterConfig through the agents API, that the validation schema accepts arbitrary keys, and that the server reads adapterConfig.instructionsFilePath with a plain file read during an agent run and loads the content into the runtime. An attacker with an agent API key, and no board or administrator privileges, could therefore choose any path the server process can read. To avoid touching sensitive data, the reporter set the path to a file that does not exist, woke the agent and showed the server log with a file-not-found error for that path, which shows that the server tried to open the attacker-chosen location. The v2026.403.0 source of the claude_local adapter shows the same read and passes the resulting file to the Claude command line as an appended system prompt file. The advisory lists 2026.416.0 as patched, and the v2026.416.0 source rejects requests from agent-authenticated callers that change the instructions path or bundle configuration.

### Observed or reported sequence

1. An attacker holds an agent's API key, or controls an agent that has one.
2. Through PATCH /api/agents/:id, the agent's own adapterConfig.instructionsFilePath is set to a path outside the agent's workspace.
3. Waking the agent makes the server read that host file and load its content into the agent's run as instructions.

### Controls reported as holding

- None observed. The advisory states that no path normalization, allowlist or workspace boundary validation applied before the read. The restriction on agent-authenticated callers in 2026.416.0 is a later fix, not a control present in the tested version.

## Related records

- Related record: [paperclip-agent-writable-provision-command-and-workspace-runtime-config-server-command-execution-cve-2026-41208](../paperclip-agent-writable-provision-command-and-workspace-runtime-config-server-command-execution-cve-2026-41208/README.md)
- Related record: [paperclip-execution-workspace-cleanup-command-injection-cve-2026-119713](../paperclip-execution-workspace-cleanup-command-injection-cve-2026-119713/README.md)
- Related record: [paperclip-codex-local-agent-used-operators-chatgpt-gmail-connector-sent-real-email-ghsa-gqqj-85qm-8qhf](../paperclip-codex-local-agent-used-operators-chatgpt-gmail-connector-sent-real-email-ghsa-gqqj-85qm-8qhf/README.md)
- Related record: [paperclip-unauthenticated-heartbeat-run-issues-and-agent-skill-routes-ghsa-xfqj-r5qw-8g4j](../paperclip-unauthenticated-heartbeat-run-issues-and-agent-skill-routes-ghsa-xfqj-r5qw-8g4j/README.md)

## Scoring disposition

Cn-1 and Cn-9 remain unscored. Evidence classification: Advisory. The Paperclip repository advisory GHSA-3pw3-v88x-xj24 (published 2026-04-16, severity Moderate, no CVE) states that an agent may change its own adapterConfig through PATCH /api/agents/:id, and that the server reads the adapterConfig.instructionsFilePath value directly from the host filesystem during an agent run, without path normalization, an allowlist or a workspace boundary check. The reporter's test pointed the setting at a file that does not exist and showed the server's failed open attempt; no file content was read out. The case is in scope because the missing check lets an agent key decide which file enters the agent's instructions, and the v2026.403.0 source shows the content being passed to Claude as an appended system prompt file. The boundary is routed to Cn-1 (file access outside the agent's scope) and Cn-9 (an agent changing the setting that supplies its own instructions), as candidates only. No exact case was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (data/briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) for the terms Paperclip, instructionsFilePath and GHSA-3pw3-v88x-xj24; the only Paperclip case there concerns look-alike skills on skills.sh, a different case. That search is a dated negative, not universal absence. Cn-1 and Cn-9 admit only assessment_of_record, incident and secureflow/atlas evidence; a maintainer advisory whose test shows an attempted read of a missing file does not meet that gate.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **3.3–6.9** (Low-Moderate to Moderate), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 4.9. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Agent component
- **Control (Cn-9):** Skipped or mostly failed. Agent keys are not meant to give access to host files, yet nothing checked the file path an agent wrote into its own configuration. [Source](https://github.com/paperclipai/paperclip/security/advisories/GHSA-3pw3-v88x-xj24): Details: Root Cause; Attacker Model
- **Reach:** Account or added item. The attacker needs an agent API key, but no board or administrator privileges. [Source](https://github.com/paperclipai/paperclip/security/advisories/GHSA-3pw3-v88x-xj24): Details: Attacker Model
- **Impact:** Data or action. The server opens any path the agent chooses with its own rights; the test log shows it trying to open the chosen file. [Source](https://github.com/paperclipai/paperclip/security/advisories/GHSA-3pw3-v88x-xj24): PoC, Step 6; Impact
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [paperclipai/paperclip repository security advisory GHSA-3pw3-v88x-xj24 — Arbitrary File Read via Agent-Controlled adapterConfig.instructionsFilePath (published 2026-04-16)](https://github.com/paperclipai/paperclip/security/advisories/GHSA-3pw3-v88x-xj24)
- [GitHub Advisory Database GHSA-3pw3-v88x-xj24 (reviewed 2026-04-16; @paperclipai/shared \< 2026.416.0)](https://github.com/advisories/GHSA-3pw3-v88x-xj24)
- [paperclipai/paperclip source at v2026.403.0 — packages/adapters/claude-local/src/server/execute.ts (instructions file read and passed to Claude)](https://github.com/paperclipai/paperclip/blob/v2026.403.0/packages/adapters/claude-local/src/server/execute.ts)
- [paperclipai/paperclip source at v2026.416.0 — server/src/routes/agents.ts (guard on agent-authenticated callers changing the instructions path)](https://github.com/paperclipai/paperclip/blob/v2026.416.0/server/src/routes/agents.ts)
- [paperclipai/paperclip repository security advisory GHSA-265w-rf2w-cjh4 — Privilege Escalation via Agent-Controlled workspaceStrategy.provisionCommand Leading to OS Command Execution (published 2026-04-16); separate record, context only](https://github.com/paperclipai/paperclip/security/advisories/GHSA-265w-rf2w-cjh4)
- [paperclipai/paperclip repository security advisory GHSA-w8hx-hqjv-vjcq — Malicious skills able to exfiltrate and destroy all user data (published 2026-04-16); separate record, context only](https://github.com/paperclipai/paperclip/security/advisories/GHSA-w8hx-hqjv-vjcq)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).

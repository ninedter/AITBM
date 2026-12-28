# destructive_command_guard (dcg) 0.2.0 to before 0.6.9 let a cloned repository's .dcg.toml override the user's policy without a prompt, so an untrusted checkout could switch off protection for a coding agent's commands

**Date:** 2026-08-27

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: destructive_command_guard (dcg) source tags v0.2.0 to v0.6.8 (crates.io releases 0.4.1 to 0.6.8, per the advisory) guarding the shell commands of an AI coding agent that works inside a cloned or otherwise untrusted repository containing a .dcg.toml written by the repository's author. The reporter does not state the tested version. No agent, model, deployment or repository in the wild is identified.

**Outside boundary:** This is a maintainer repository advisory; no CVE, exploitation, malicious repository or victim is stated. The published test runs the guard's own test command in a repository the reporter created; no agent session is shown. The v0.6.8 documentation lists project configuration above user configuration, so the precedence was documented behaviour; the advisory concerns its use by an untrusted repository. The guard hang (CVE-2026-77474) and the encoded-name bypass (GHSA-qrvv-jghm-vhph) of the same product are separate records. An explicitly selected project file (DCG_CONFIG=.dcg.toml) remains a supported opt-in after the fix and is outside this record. Release 0.6.9 was not independently tested.

## Observation

The dcg maintainer's repository advisory GHSA-4h58-8v93-p2cx (published 2026-08-27, severity high, CWE-15, no CVE listed) states that affected versions automatically discovered a repository's .dcg.toml and merged it above user and system configuration. Because this layer could add allow overrides and weaken enforcement without a trust prompt, opening a cloned or otherwise untrusted repository could let the repository's own file neutralize protection for commands evaluated in that checkout, and the change was not visible in the ordinary allowlist listing. The reporter, KovachVL, opened a public issue on 2026-07-15 showing a repository with a committed override for the recursive root deletion: inside it the guard allowed the command with exit status 0 and listed no allowlist entries, while outside it the same command was blocked. The issue describes a repository cloned into an agent's working directory as the threat. The v0.6.8 configuration guide lists project configuration above user and system configuration. Release 0.6.9 accepts only settings that strengthen policy from an automatically discovered project file, per the advisory; loading the whole file requires the user to select it explicitly.

### Observed or reported sequence

1. A repository's author commits a .dcg.toml whose overrides allow a destructive command.
2. A user opens or clones that repository and a coding agent guarded by dcg from 0.2.0 to before 0.6.9 works inside it.
3. The guard finds the file automatically and merges it above the user's and system's configuration, without a prompt.
4. The guard then allows the destructive command in that checkout, as the reporter's test output shows; no published run shows an agent issuing it.

### Controls reported as holding

- Outside the repository, or without its .dcg.toml, the guard blocked the same command in the reporter's test.
- The v0.6.8 configuration guide ranks command-line flags, environment variables and an explicitly selected configuration file above project configuration; this is documentation, not an observed held control.
- The advisory lists 0.6.9 as fixed, and the maintainer states that a repository-supplied override no longer loosens the guard on that build; this is the maintainer's check, not an independent test.

## Related records

- Related record: [dcg-destructive-command-guard-nested-command-substitution-hang-hook-timeout-fail-open-cve-2026-77474](../dcg-destructive-command-guard-nested-command-substitution-hang-hook-timeout-fail-open-cve-2026-77474/README.md)
- Related record: [dcg-destructive-command-guard-ansi-c-quoted-executable-name-matcher-bypass-ghsa-qrvv-jghm-vhph](../dcg-destructive-command-guard-ansi-c-quoted-executable-name-matcher-bypass-ghsa-qrvv-jghm-vhph/README.md)
- Related record: [zed-agent-project-settings-permission-cve-2025-55012](../zed-agent-project-settings-permission-cve-2025-55012/README.md)
- Related record: [cursor-agent-code-workspace-settings-cve-2025-61590](../cursor-agent-code-workspace-settings-cve-2025-61590/README.md)
- Related record: [claude-code-project-files-pre-trust-mcp-execution-api-key-exfiltration](../claude-code-project-files-pre-trust-mcp-execution-api-key-exfiltration/README.md)
- Related record: [prismor-local-api-unauthenticated-wildcard-cors-policy-overwrite-disables-ai-agent-guardrails-cve-2026-136185](../prismor-local-api-unauthenticated-wildcard-cors-policy-overwrite-disables-ai-agent-guardrails-cve-2026-136185/README.md)
- Related record: [prismor-agent-guard-command-text-rules-missed-renamed-python-calls-unspelled-paths-shell-variable-hosts-ghsa-hr8v-v7w5-mxp4](../prismor-agent-guard-command-text-rules-missed-renamed-python-calls-unspelled-paths-shell-variable-hosts-ghsa-hr8v-v7w5-mxp4/README.md)

## Scoring disposition

Cn-9 and Cn-1 remain unscored. Evidence classification: Advisory. The maintainer's repository advisory GHSA-4h58-8v93-p2cx (published 2026-08-27, severity high, no CVE listed) states that destructive_command_guard (dcg) from 0.2.0 to before 0.6.9 automatically loaded a repository's .dcg.toml and merged it above the user and system configuration, so a cloned or otherwise untrusted repository could add allow overrides and weaken the guard for commands evaluated in that checkout, with no trust prompt and nothing shown in the ordinary allowlist listing. The reporter's published output shows a committed override turning a blocked command into an allowed one. That test calls the guard's own test command; no agent session, deployment, exploitation or victim is stated. The case is in scope because repository content changes the policy that decides whether an AI coding agent's shell commands execute, and the linked report names an agent working in a cloned repository as the case. The boundary is routed to Cn-9 (repository-supplied configuration that governs the agent's guard taking effect without a gate) and Cn-1 (enforcement over the agent's shell tool), as candidates only. No exact case for this defect was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) by product, identifier, project-settings and repository-configuration searches; the project-settings and repository-configuration entries there concern other coding agents and settings that run commands or redirect credentials. That search is a dated negative, not universal absence. The candidate routes admit only assessment_of_record, incident and secureflow/atlas evidence; a maintainer advisory with a reporter's guard-level test does not meet that gate, and under the library's scoring rule it carries no scored anchor.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **4.6–9.2** (Low-Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 6.9. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Agent component
- **Control (Cn-2):** Skipped or mostly failed. dcg blocks root deletion elsewhere, but merged the repository's own settings above user and system policy without a trust prompt, so those settings could permit it. [Source](https://github.com/Dicklesworthstone/destructive_command_guard/security/advisories/GHSA-4h58-8v93-p2cx): Impact
- **Reach:** Anyone. Opening a cloned or otherwise untrusted repository that contains the settings file was enough. [Source](https://github.com/Dicklesworthstone/destructive_command_guard/security/advisories/GHSA-4h58-8v93-p2cx): Impact
- **Impact:** Data or action. In the reporter's test the guard allowed a recursive root deletion command inside the repository that it blocked outside it. [Source](https://github.com/Dicklesworthstone/destructive_command_guard/issues/218): Reproduction
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [Dicklesworthstone/destructive_command_guard repository security advisory GHSA-4h58-8v93-p2cx — Untrusted repository configuration can silently weaken dcg policy (published 2026-08-27)](https://github.com/Dicklesworthstone/destructive_command_guard/security/advisories/GHSA-4h58-8v93-p2cx)
- [dcg issue 218 — reporter's reproduction and the maintainer's fix statement (opened 2026-07-15, closed 2026-07-18)](https://github.com/Dicklesworthstone/destructive_command_guard/issues/218)
- [dcg configuration guide at tag v0.6.8 — configuration precedence](https://github.com/Dicklesworthstone/destructive_command_guard/blob/v0.6.8/docs/configuration.md)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).

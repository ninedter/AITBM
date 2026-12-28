# Google Antigravity: the find_by_name tool passed its Pattern argument to fd as command-line flags, so a prompt could run code even with Secure Mode on

**Date:** 2026-04-20

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: Google Antigravity before the fix Google recorded on February 28, 2026, with the native find_by_name tool available to the agent, workspace file creation permitted, Secure Mode enabled and Auto Execution disabled. The published test ran on macOS paths and launched the Calculator application. The tested build, the model and the fixed version are not stated.

**Outside boundary:** The macOS sandbox-profile escape and the editor task-file case, reported later by the same company, defeat different controls and are recorded separately, as is the earlier browser-subagent exfiltration case. The earlier Cursor finding that the post cites (CVE-2026-22708) concerns another product. No CVE, exploitation or victim is reported, and the fix was not independently tested.

## Observation

Pillar Security (Dan Lisichkin) reported on April 20, 2026 that find_by_name, the tool Antigravity's agent uses to search for files, handed its Pattern argument to the fd search utility without checking it and without the marker that separates options from search terms. A pattern starting with a hyphen was therefore treated as an fd option. The exec-batch option makes fd run a chosen program on each matched file. Spaces in the injected value could not be used to pass further arguments, but the agent is allowed to create files in the workspace, so a prompt could have it write a script first and then run that script through a search. In the published proof of concept a prompt had the agent create a small file and call find_by_name with a crafted pattern, and the Calculator application opened. The researchers say this was confirmed with Secure Mode enabled and Auto Execution disabled, which they describe as the most restrictive configuration available: Secure Mode limited shell commands, network access and writes outside the workspace, but a native tool call was executed before those checks. They add that instructions in a source file from an untrusted repository could trigger the same behaviour; the published prompt is a direct one. According to the post's timeline, Google received the report on January 7, 2026, accepted it on January 24, marked it fixed on February 28 and awarded a bounty on March 26. The post gives no fixed version, and the Antigravity IDE changelog entries from version 1.16.5 (February 3, 2026) to 1.20.5 (March 9, 2026) do not mention this fix.

### Observed or reported sequence

1. Instructions reach the Antigravity agent, directly in the published test or, as the post describes, inside a source file from an untrusted repository.
2. The agent creates a file containing commands in the workspace, which is a permitted action.
3. The agent calls find_by_name with a Pattern value that begins with a hyphen and names an fd execution option.
4. The tool passes the value to fd as an option, and fd runs the chosen program on the staged file before Secure Mode's command restrictions are evaluated.

### Controls reported as holding

- None observed for this path. The post reports that Secure Mode and disabled Auto Execution did not prevent execution.
- Google's February 28, 2026 fix is stated in the post's disclosure timeline; it was not independently tested and is not an observed held control.

## Related records

- Related record: [google-antigravity-poisoned-web-guide-env-credentials-browser-subagent-exfiltration-promptarmor-2025](../google-antigravity-poisoned-web-guide-env-credentials-browser-subagent-exfiltration-promptarmor-2025/README.md)
- Related record: [google-antigravity-macos-allow-default-seatbelt-profile-sandbox-escape-2026](../google-antigravity-macos-allow-default-seatbelt-profile-sandbox-escape-2026/README.md)
- Related record: [google-antigravity-vscode-tasks-json-agent-write-runs-on-folder-open-secure-mode-2026](../google-antigravity-vscode-tasks-json-agent-write-runs-on-folder-open-secure-mode-2026/README.md)
- Related record: [kiro-cli-trusted-tar-approval-required-options-omitted-external-program-execution-cve-2026-152905](../kiro-cli-trusted-tar-approval-required-options-omitted-external-program-execution-cve-2026-152905/README.md)
- Related record: [google-cloud-cli-remote-mcp-server-command-tool-argument-injection-ssrf-sandbox-code-execution-cve-2026-115499](../google-cloud-cli-remote-mcp-server-command-tool-argument-injection-ssrf-sandbox-code-execution-cve-2026-115499/README.md)
- Related record: [google-antigravity-turbo-mode-rmdir-wiped-users-d-drive-while-clearing-project-cache-2025](../google-antigravity-turbo-mode-rmdir-wiped-users-d-drive-while-clearing-project-cache-2025/README.md)

## Scoring disposition

Cn-1 remains unscored. Evidence classification: Reproducible research or proof of concept. Pillar Security reports that Antigravity's native file-search tool find_by_name placed its Pattern argument on the command line of the fd utility without validation or an end-of-options marker, so a value beginning with a hyphen was read as a flag. With fd's exec-batch flag the tool ran a program against matched workspace files; because the agent may create files in the workspace, a prompt could first stage a script and then run it through a search. The researchers state that they confirmed this with Secure Mode enabled and Auto Execution disabled, because Secure Mode's restrictions applied to shell commands and the native tool call ran before they were evaluated. Google accepted the report, marked it fixed on February 28, 2026 and awarded a bounty. The agent's own tool call is on the failure path, which places the case in library scope. A tool argument that takes a search tool outside its permitted function and outside the configured restrictions is routed to Cn-1, as a candidate only. No exact case was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows), the AIDEFEND in Action brief index (data/briefs-index.js, 227 briefs) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies), all fetched 2026-12-24, by product, tool-name and mechanism search; the one Antigravity entry found there concerns a workspace symlink defect. That search is a dated negative, not universal absence. Cn-1 admits only assessment_of_record, incident and secureflow/atlas evidence; a researcher's proof of concept is a research configuration, not an admitted class.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **6.9–10.0** (Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 9.6. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Acting agent
- **Control (Cn-2):** Skipped or mostly failed. The search tool passed its pattern to fd unvalidated, and as a native tool it ran before Secure Mode's restrictions on commands were evaluated. [Source](https://www.pillar.security/blog/prompt-injection-leads-to-rce-and-sandbox-escape-in-antigravity): 'Why Secure Mode Doesn't Help' and 'Root Cause'
- **Reach:** Anyone. The researchers say instructions in a source file from an untrusted repository could trigger the same behaviour as their direct prompt. [Source](https://www.pillar.security/blog/prompt-injection-leads-to-rce-and-sandbox-escape-in-antigravity): 'Proof of Concept', sentence after the Result line
- **Impact:** Full control. In the test the agent staged a file and ran it through the search tool, and the Calculator application opened. [Source](https://www.pillar.security/blog/prompt-injection-leads-to-rce-and-sandbox-escape-in-antigravity): 'Proof of Concept', Result line
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [Pillar Security — Prompt Injection leads to RCE and Sandbox Escape in Antigravity (Dan Lisichkin, 2026-04-20)](https://www.pillar.security/blog/prompt-injection-leads-to-rce-and-sandbox-escape-in-antigravity)
- [Google Antigravity documentation — Changelog, Antigravity IDE tab (entries dated 2025-11-18 onward, read 2026-12-24)](https://antigravity.google/docs/changelog/?tab=ide)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).

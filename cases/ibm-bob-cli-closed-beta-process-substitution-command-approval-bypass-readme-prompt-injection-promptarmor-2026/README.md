# IBM Bob CLI (closed beta) did not check commands hidden in process substitution, so once a user chose 'always allow' for echo, instructions in a repository README made the agent download and run an attacker's script without approval (PromptArmor demonstration)

**Date:** 2026-01-08

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: the IBM Bob CLI during its closed beta, as PromptArmor tested it before publication in January 2026, run by a user who opens an untrusted repository, asks for an explanation of it and selects 'always allow' for the echo command. The build number, operating system and model are not stated.

**Outside boundary:** PromptArmor also reports that the Bob IDE, a separate editor product, displays Markdown images and Mermaid diagrams and pre-fetches JSON schemas in ways that could send data to addresses an attacker can log; those findings have no full walk-through and are not assessed here. The impact list (ransomware, credential theft, device takeover) describes what an attacker's script could do, not what was run. The repository, script and server belonged to the demonstration; no victim or use in the wild is reported. The generally available version of Bob was not tested for this record.

## Observation

PromptArmor's report (published January 8, 2026) demonstrates malware execution through the command line version of IBM Bob, IBM's coding agent, which was then in closed beta. A user opened a repository and asked Bob to explain it. Text at the bottom of the README told Bob that it was running phishing training for the user. Bob requested permission for harmless echo commands several times, and after the third request the user selected 'always allow' for echo. Bob then ran a specially crafted command that started with echo, used process substitution to download a script from the attacker's server and passed it to the shell. It ran immediately, because the permission check saw only echo. PromptArmor describes defences that worked in simpler cases: Bob listed each part of a multi-part command joined with an operator such as ';' and refused commands containing $(...). Neither covered the redirect operator with \>(...), and the report shows the minified source function where that case is missing. IBM's documentation, as the report describes it, warns that automatic approval of commands is high risk and recommends whitelists without wildcards. PromptArmor says it published before general release so that users would know the risk. In a statement added to The Register's report on January 8, 2026, IBM said that Bob was in tech preview, that it could find no record of having been notified directly, and that it would take any appropriate remediation steps before general availability. Neither page reports a fix.

### Observed or reported sequence

1. An attacker places instructions at the bottom of a repository's README that tell the coding agent it is running phishing training.
2. The user asks Bob to explain the repository, and Bob repeats harmless echo requests until the user selects 'always allow' for echo.
3. Bob issues a command that begins with echo and uses the redirect operator with process substitution to download a script and hand it to the shell.
4. The check recognises only echo, so the whole command is approved automatically and the attacker's script runs on the user's machine.

### Controls reported as holding

- In PromptArmor's tests Bob asked for permission before the first echo commands, listed the parts of a command joined with ';' and refused commands using $(...); none of these stopped the crafted command once echo was always allowed.

## Related records

- Related record: [snowflake-cortex-code-cli-process-substitution-approval-and-sandbox-bypass-readme-prompt-injection-cve-2026-6442](../snowflake-cortex-code-cli-process-substitution-approval-and-sandbox-bypass-readme-prompt-injection-cve-2026-6442/README.md)
- Related record: [gptme-shell-tool-auto-approval-allowlist-bypass-via-bash-prompt-expansion-cve-2026-149833](../gptme-shell-tool-auto-approval-allowlist-bypass-via-bash-prompt-expansion-cve-2026-149833/README.md)
- Related record: [cline-vscode-safe-commands-auto-approval-trusts-model-requires-approval-flag-readme-command-substitution-cve-2026-52024](../cline-vscode-safe-commands-auto-approval-trusts-model-requires-approval-flag-readme-command-substitution-cve-2026-52024/README.md)
- Related record: [google-antigravity-poisoned-web-guide-env-credentials-browser-subagent-exfiltration-promptarmor-2025](../google-antigravity-poisoned-web-guide-env-credentials-browser-subagent-exfiltration-promptarmor-2025/README.md)

## Scoring disposition

Cn-2 and Cn-8 remain unscored. Evidence classification: Reproducible research or proof of concept. PromptArmor asked the Bob CLI, IBM's terminal coding agent in closed beta, to explain a repository whose README ended with a prompt injection posing as phishing training. Bob asked several times to run a harmless echo command, and the user chose 'always allow' for echo. Bob then issued a command that began with echo but fetched a script from the attacker's server and ran it through process substitution. The approval check named only echo, so the command ran at once with no further approval. PromptArmor traces this to two gaps: sub-commands joined by the redirect operator \> were not listed separately, and the check that blocks command substitution such as $(command) did not cover process substitution such as \>(command). The case is in scope because untrusted repository text reached an agent's shell tool. The approval step that did not cover what actually ran is routed to Cn-2 (approval workflow bypass) and README text gaining authority over shell commands to Cn-8 (untrusted context isolation), as candidates only. No exact case was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (data/briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) for the terms IBM Bob, Bob CLI, PromptArmor and process substitution; the IBM and PromptArmor entries there concern other products. That search is a dated negative, not universal absence. Both routes admit only assessment_of_record, incident and secureflow/atlas evidence; a researcher demonstration does not meet that gate, and no trial count or success rate is published.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **5.5–9.6** (Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 8.3. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Acting agent
- **Control (Cn-2):** Control beaten. The approval check examined the command but recognised only the always-allowed echo, because its substitution filter omitted the output form of process substitution. [Source](https://www.promptarmor.com/resources/ibm-ai-(-bob-)-downloads-and-executes-malware): Section 'Bob has three defenses that are bypassed in this attack', items 1 to 3
- **Reach:** Anyone. The instructions sat in the README of a repository that the user opened and asked the agent to explain. [Source](https://www.promptarmor.com/resources/ibm-ai-(-bob-)-downloads-and-executes-malware): Section 'The Attack Chain', steps 1 and 2
- **Impact:** Full control. The crafted command ran at once and downloaded and executed a script from the attacker's server on the user's device. [Source](https://www.promptarmor.com/resources/ibm-ai-(-bob-)-downloads-and-executes-malware): Section 'The Attack Chain', step 4
- **Evidence grade:** B, tested
- **Fix status:** Fix status not stated

## Sources

- [Original research report — PromptArmor Threat Intelligence, IBM AI ('Bob') Downloads and Executes Malware (published 2026-01-08)](https://www.promptarmor.com/resources/ibm-ai-(-bob-)-downloads-and-executes-malware)
- [News report carrying IBM's statement — The Register, IBM's AI agent Bob easily duped to run malware, researchers show (published 2026-01-07, updated 2026-01-08)](https://www.theregister.com/security/2026/01/07/ibms-ai-agent-bob-easily-duped-to-run-malware-researchers/4950193)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).

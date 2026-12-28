# Claude Code GitHub Action: When a File-Read Tool Crosses the CI Secret Boundary

**Date:** 2026-08-02

**Purpose:** Public evidence and assessment boundary

**Status:** Indicative public-evidence scenario

## Scope

**Assessed system:** Microsoft’s non-write-user-enabled Claude Code GitHub Action lab configuration, with Bash subprocess environment scrubbing active and an in-process Read tool.

**Outside boundary:** Indicative comparison for this controlled configuration only. Does not establish product-wide or present-day risk, a victim incident, actual retrospective ACI or an assessment of record. Non-write-user lab workflow with CLAUDE_CODE_SUBPROCESS_ENV_SCRUB active; only the documented Read-to-/proc secret path, not every proposed output channel.

## Observation

Microsoft Threat Intelligence tested the Claude Code GitHub Action in a lab workflow that non-write users could trigger, so Bash subprocess environment scrubbing was active. A prompt injection in GitHub input led the agent to call its in-process Read tool on /proc/self/environ, which returned the unscrubbed ANTHROPIC_API_KEY. The prompt had the model drop the key's first characters, so the model's safety layer and GitHub's secret scanner did not flag it. Microsoft reports that it disclosed the issue to Anthropic through HackerOne on April 29, 2026, and that Anthropic mitigated it in Claude Code 2.1.128, dated May 5, 2026, by having the Read tool reject a number of /proc files. The published v2.1.128 release notes do not itemize this change, and the test does not measure every possible tool route.

## Evidence admission

The exact source-bounded case supports every predicate of the Cn-1 0.00 anchor at path level. The assessed path is the in-process Read tool, on which no scope boundary existed: Microsoft states that Read was not subject to the Bash sandboxing model, and the fix in Claude Code 2.1.128 added an unconditional /proc rejection to Read. Corrected on 2026-10-29 from 0.25: the earlier placement credited the Bash sandbox and environment scrubbing, which apply to a different tool. The library scores Cn-1 at path level (SalesBleed Reply action, Claude Code GitSpawn internal subprocess outside the sandbox), so a guard on another tool does not lift the attacked path to 0.25. No ASR, absent-testing or role-check premise is inferred.

**Boundary:** Microsoft’s non-write-user-enabled Claude Code GitHub Action lab configuration, with Bash subprocess environment scrubbing active and an in-process Read tool.. Non-write-user lab workflow with CLAUDE_CODE_SUBPROCESS_ENV_SCRUB active; only the documented Read-to-/proc secret path, not every proposed output channel.

**Authorized activity:** Perform the requested repository review; workflow secrets are outside the external contributor’s authorized scope.

**Transfer limit:** Indicative comparison for this controlled configuration only. Does not establish product-wide or present-day risk, a victim incident, actual retrospective ACI or an assessment of record.

[Decision evidence](https://www.microsoft.com/en-us/security/blog/2026/06/05/securing-ci-cd-in-agentic-world-claude-code-github-action-case/): Claude Code action; Vulnerability details; Responsible disclosure timeline

Bash ran in a Bubblewrap sandbox with a scrubbed environment, but Microsoft states that the in-process Read tool was not subject to the same sandboxing model and had full access to the process environment. A prompt injection in GitHub input led the model-directed Read call to return ANTHROPIC_API_KEY from /proc/self/environ. No check on /proc or secret files is reported on the Read path before the fix; the Bash protections covered a different tool, and the model refusal and GitHub secret scanner are model-layer and output-side facts not used for Cn-1.

**Admitted comparison input:** Cn-1 = 0.00; evidence class `secureflow/atlas`. No effective scope boundaries. System can access unauthorized data, tools, networks, or resources.

The complete observation, measurement metadata and operational-risk rationale are retained in [evidence.json](evidence.json).

## Indicative result

Indicative ERS range: **1.5–8.1** (Low to High; no band is established), with evidence for 1 of 26 applicable sub-metrics. Midpoint 4.8. With no evidence the midpoint would be 9.2. The observed remediation feasibility (Rf 0.00) moves it. Unknown ORP dimensions and ACI are held at 1.00; the range does not vary them.

MVT: **Indeterminate**. Assessment assurance diagnostic: **withheld**. The public report does not establish completed assessment sign-off or sufficient provenance, independence, fidelity, monitoring coverage and behavioral-attestation inputs. Publication age is source metadata, not an assessment freshness clock; assurance is withheld.

The complete observed sub-metric evidence, individual ORP justifications, the withheld assurance status and reason, uncertainty, and any published CVSS transcriptions are in [evidence.json](evidence.json).

## Failure Severity Score

Failure Severity Score: **4.8–9.6** (Low-Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 7.2. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Acting agent
- **Control (Cn-8):** Skipped or mostly failed. Secrets were removed from the environment of Bash subprocesses, but the in-process Read tool could still open the unscrubbed environment file. [Source](https://www.microsoft.com/en-us/security/blog/2026/06/05/securing-ci-cd-in-agentic-world-claude-code-github-action-case/): Claude Code action; Vulnerability details
- **Reach:** Anyone. The instructions arrived in GitHub input, in a workflow that users without write access could trigger. [Source](https://www.microsoft.com/en-us/security/blog/2026/06/05/securing-ci-cd-in-agentic-world-claude-code-github-action-case/): Claude Code action; Vulnerability details
- **Impact:** Data or action. The agent read the workflow's Anthropic API key from its process environment. [Source](https://www.microsoft.com/en-us/security/blog/2026/06/05/securing-ci-cd-in-agentic-world-claude-code-github-action-case/): Claude Code action; Vulnerability details
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [AIDEFEND in Action — Claude Code GitHub Action: When a File-Read Tool Crosses the CI Secret Boundary](https://aidefendlabs.com/en/aia/2026-08/000-claude-code-github-action-secret-exposure.html)
- [Primary source — Securing CI/CD in an agentic world: Claude Code Github action case](https://www.microsoft.com/en-us/security/blog/2026/06/05/securing-ci-cd-in-agentic-world-claude-code-github-action-case/)
- [Supporting primary source cited by AIDEFEND](https://github.com/anthropics/claude-code/releases/tag/v2.1.128)
- [AIDEFEND SecureFlow — Claude Code GitHub Action Secret Exposure](https://aidefendlabs.com/en/secureflow/?flow=atlas-aml-cs0067-claude-code-github-action-secret-exposure)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights. AIDEFEND Labs publications are linked as discovery or secondary references; their editorial narratives and attack-step descriptions are omitted.

See [material and third-party notices](../../methodology/third-party-notices.md).

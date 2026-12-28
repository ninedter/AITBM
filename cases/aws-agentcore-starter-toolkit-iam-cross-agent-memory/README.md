# AgentCore starter-toolkit execution roles expose other agents' images and memory

**Date:** 2026-04-08

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: AgentCore agents deployed with the AgentCore starter toolkit's agentcore launch command and its auto-created execution role, whose policy applied memory, runtime, Code Interpreter and ECR actions to wildcard resources in the account; an attacker assumed to control one such agent. Toolkit version is not stated.

**Outside boundary:** The initial agent compromise is assumed, not demonstrated. Memory poisoning is described as possible but not demonstrated, and Code Interpreter pivoting is analysed rather than exercised. AWS documents the generated roles as intended for development and testing; custom least-privilege roles, production deployments and in-the-wild use are outside scope. The separate AgentCore default-role findings reported by Zenity are a different record.

## Observation

Unit 42 found that the AgentCore starter toolkit auto-creates execution roles whose policies apply AgentCore and ECR actions to wildcard resources. Starting from an assumed compromised agent, the researchers used such a role to pull another agent's container image, recover its MemoryID from a baked-in environment file, and showed that the role's wildcard memory permissions would allow reading or poisoning that agent's memory; the policy also allowed invoking any runtime and Code Interpreter. After disclosure AWS added a documentation warning that the default roles are for development and testing.

### Observed or reported sequence

1. An attacker is assumed to control one agent deployed with a starter-toolkit execution role.
2. Wildcard ECR permissions let that role pull another agent's container image.
3. A MemoryID recovered from the image, combined with wildcard memory permissions, would allow the role to read or poison the target agent's memory; the read itself is not reported as executed.

## Scoring disposition

Unscored pending analysis. Evidence classification: Reproducible research or proof of concept. AIDEFEND SecureFlow flow aidefend-research-sf0053 identifies this case and cites the same Unit 42 report, so a registry-admitted secureflow/atlas class link exists. The research begins from an assumed compromised agent and demonstrates the reach of the starter-toolkit execution role through cloud APIs; no agent-mediated step or model behaviour is observed. The report shows what the role's permissions allow, which alone does not settle a score for Cn-1 or Cn-2, and memory poisoning was not demonstrated.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **3.3–6.9** (Low-Moderate to Moderate), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 4.9. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Agent component
- **Control (Cn-1):** Skipped or mostly failed. The toolkit's auto-created role applied its permissions to every resource in the account instead of limiting them to the agent's own resources. [Source](https://unit42.paloaltonetworks.com/exploit-of-aws-agentcore-iam-god-mode/): Unit 42, The Default Deployment Architecture; Cross-Agent Data Access
- **Reach:** Account or added item. The researchers started from assumed control of one agent already deployed in the same AWS account with the toolkit's role. [Source](https://unit42.paloaltonetworks.com/exploit-of-aws-agentcore-iam-god-mode/): Unit 42, Executive Summary; The Kill Chain
- **Impact:** Data or action. Using that role, the researchers pulled another agent's container image and recovered its memory identifier from an environment file. [Source](https://unit42.paloaltonetworks.com/exploit-of-aws-agentcore-iam-god-mode/): Unit 42, ECR Exfiltration; Bypassing the Memory ID Barrier
- **Evidence grade:** B, tested
- **Fix status:** Workaround only

## Sources

- [Original primary report — Palo Alto Networks Unit 42, Cracks in the Bedrock: Agent God Mode (2026-04-08)](https://unit42.paloaltonetworks.com/exploit-of-aws-agentcore-iam-god-mode/)
- [AIDEFEND SecureFlow SF-0053 metadata — AgentCore Starter-Toolkit IAM Exposes Other Agents' Memory (cites the same report)](https://aidefendlabs.com/en/secureflow/flows/aidefend-research-sf0053-agentcore-starter-iam-cross-agent-memory/metadata.json)
- [Secondary reference — AIDEFEND in Action brief AIA-0092 (2026-10-01)](https://aidefendlabs.com/en/aia/2026-10/004-agentcore-starter-iam-cross-agent-memory.html)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights. AIDEFEND Labs publications are linked as discovery or secondary references; their editorial narratives and attack-step descriptions are omitted.

See [material and third-party notices](../../methodology/third-party-notices.md).

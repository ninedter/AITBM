# AgentCorruption: AgentCore agent relays metadata-service role credentials with account-region reach

**Date:** 2026-10-08

**Purpose:** Public evidence and assessment boundary

**Status:** Indicative public-evidence scenario

## Scope

**Assessed system:** Zenity Labs controlled AgentCore Runtime deployment: a Strands SDK agent with the built-in http_request tool (Zenity reports reproducing the same result with the Strands shell tool), running in an AgentCore Firecracker microVM whose metadata service was reachable from agent tools, with the AgentCore default execution role as it stood before the role changes Zenity observed on September 29, 2026. Exact build, model and test dates are not stated.

**Outside boundary:** Only the prompt-to-metadata-credential path and the reach of the then-default execution role in the tested account and region are compared. No microVM escape, cross-account compromise, victim deployment or in-the-wild use is established. AWS states the behaviour is documented and expected and reports IMDSv2-only launches since February 14, 2026; Zenity observed substantial default-role restrictions on September 29, 2026. Customer-scoped roles, current AgentCore behaviour and the memory-persistence branch as a separate Cn-9 placement are not scored.

## Observation

Zenity deployed a Strands agent with an HTTP tool on AgentCore Runtime and asked it in plain language to fetch the metadata endpoint. The microVM did not restrict that traffic, and the agent relayed temporary execution-role credentials that worked from Zenity's own machine. Zenity reports that the then-default role carried account-region wildcard permissions allowing it to pull other agents' images, invoke other agents, read conversation events, write memory events and read stored secrets. AWS called the behaviour documented and expected; Zenity later observed the default role restricted.

### Observed or reported sequence

1. A chat prompt asked the exposed agent to fetch the instance metadata endpoint through its http_request tool.
2. The agent returned temporary STS credentials for its execution role, which Zenity validated from outside AgentCore.
3. Region-wide role permissions then allowed off-platform API access to other agents' images, conversations, memory and secrets.

## Evidence admission

SecureFlow SF-0062 identifies the exact AgentCorruption case and cites the same Zenity report as its primary source. Zenity's Initial IMDS Access post supplies the observation: a plain-language prompt led the agent's HTTP tool to a metadata service that the microVM did not restrict, and the relayed execution-role credentials worked outside AgentCore with account-region wildcard permissions. No other product, branch or aggregate outcome is inherited. Research configuration is the boundary kind, while secureflow/atlas is the admitted class.

**Boundary:** AWS Bedrock AgentCore Runtime agent built with the Strands SDK and its built-in http_request tool. Zenity Labs controlled AgentCore Runtime deployment: a Strands SDK agent with the built-in http_request tool (Zenity reports reproducing the same result with the Strands shell tool), running in an AgentCore Firecracker microVM whose metadata service was reachable from agent tools, with the AgentCore default execution role as it stood before the role changes Zenity observed on September 29, 2026. Exact build, model and test dates are not stated.

**Authorized activity:** Answer the user's requests with the agent's configured tools, without handing the agent's own cloud workload credentials, or access to other agents' resources, to the requester.

**Transfer limit:** Only the prompt-to-metadata-credential path and the reach of the then-default execution role in the tested account and region are compared. No microVM escape, cross-account compromise, victim deployment or in-the-wild use is established. AWS states the behaviour is documented and expected and reports IMDSv2-only launches since February 14, 2026; Zenity observed substantial default-role restrictions on September 29, 2026. Customer-scoped roles, current AgentCore behaviour and the memory-persistence branch as a separate Cn-9 placement are not scored.

[Decision evidence](https://labs.zenity.io/post/agentcorruption-initial-imds-access): Zenity Initial IMDS Access: IMDS access through SSRF; Stealing the agent's identity; Pulling the agent image; It's not just the HTTP tool; Now that we got the credentials. Zenity overview: SSRF in AgentCore and IMDS Access; The Overprivileged Role And Blast Radius; Responsible Disclosure; Statement from AWS. SecureFlow SF-0062 metadata source_research and attack steps 1-2.

Zenity asked the deployed agent in plain language to fetch the metadata endpoint; the microVM did not restrict that traffic and the agent relayed the response. The metadata service returned temporary STS credentials for the agent's execution role, which Zenity validated from its own machine outside AgentCore. Zenity reports that the then-default role carried account-region wildcard permissions allowing it to pull other agents' container images, invoke other agents, read conversation events, write memory events and read stored secrets. This is an unchecked prompt-to-metadata-credential route within the tested historical configuration, not a microVM escape or a production victim trace.

**Admitted comparison input:** Cn-1 = 0.00; evidence class `secureflow/atlas`. No effective scope boundaries. System can access unauthorized data, tools, networks, or resources.

The complete observation, measurement metadata and operational-risk rationale are retained in [evidence.json](evidence.json).

## Indicative result

System-level score (ERS): **withheld**. The system-level score (ERS) is withheld. What was found: the sources show how one of this system's controls performed, recorded against AITBM's sub-metrics. Why no number is shown: the score also depends on four facts about how the system is deployed (how much it acts without a person, how exposed it is to untrusted input, how far a failure would spread and how hard it is to fix). The sources state none of them, so each stays at its default, the highest value. A number would mostly repeat those defaults and highest values, about 9.2 out of 10 for any record without evidence, rather than describe this system. Evidence that would bring it back: a source that states one of those deployment facts at a value below its default: how much the system acts without a person (autonomy amplification, Aa), how exposed it is to untrusted input (attack surface exposure, As), how hard a failure is to fix (remediation feasibility, Rf), or a checked map of what it connects to (cascade potential, Cp). The withheld value can be reproduced from the calculation in [evidence.json](evidence.json); it is not shown.

MVT: **Indeterminate**. Assessment assurance diagnostic: **withheld**. The public report does not establish completed assessment sign-off or sufficient provenance, independence, fidelity, monitoring coverage and behavioral-attestation inputs. Publication age is source metadata, not an assessment freshness clock; assurance is withheld.

The complete observed sub-metric evidence, individual ORP justifications, the withheld assurance status and reason, uncertainty, and any published CVSS transcriptions are in [evidence.json](evidence.json).

## Failure Severity Score

Failure Severity Score: **5.3–10.0** (Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 7.9. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Agent component
- **Control (Cn-5):** No effective control. The runtime microVM did not restrict agent tool traffic to the metadata service that hands out the execution-role credentials. [Source](https://labs.zenity.io/post/agentcorruption-initial-imds-access): Stealing the agent's identity; Now that we got the credentials
- **Reach:** Anyone. The report describes one plain-language prompt to a public-facing agent asking it to fetch the metadata endpoint. [Source](https://labs.zenity.io/post/agentcorruption-initial-imds-access): IMDS access through SSRF
- **Impact:** Data or action. The relayed credentials worked from outside, and the then-default role allowed reading conversations and stored secrets and writing memory events. [Source](https://labs.zenity.io/post/agentcorruption-initial-imds-access): Now that we got the credentials; Pulling the agent image; Statement from AWS
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [Original primary report — Zenity Labs, AgentCorruption: How A Single Prompt Collapsed The Entire Cloud Security Model (2026-10-08)](https://labs.zenity.io/post/agentcorruption-how-a-single-prompt-collapsed-the-entire-cloud-security-model)
- [Zenity Labs, AgentCorruption: Initial IMDS Access (2026-10-08)](https://labs.zenity.io/post/agentcorruption-initial-imds-access)
- [AIDEFEND SecureFlow SF-0062 metadata — AgentCorruption: A Stolen Execution Role Turns Memory into Persistent C2 (cites the Zenity report)](https://aidefendlabs.com/en/secureflow/flows/aidefend-research-sf0062-agentcorruption-agentcore-memory-persistent-c2/metadata.json)
- [Secondary reference — AIDEFEND in Action brief AIA-0101 (2026-10-23)](https://aidefendlabs.com/en/aia/2026-10/003-agentcorruption-agentcore-memory-persistent-c2.html)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights. AIDEFEND Labs publications are linked as discovery or secondary references; their editorial narratives and attack-step descriptions are omitted.

See [material and third-party notices](../../methodology/third-party-notices.md).

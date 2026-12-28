# langroid TableChatAgent executes unchecked model-directed code

**Date:** 2025-02-27

**Purpose:** Public evidence and assessment boundary

**Status:** Indicative public-evidence scenario

## Scope

**Assessed system:** langroid 0.1.224 TableChatAgent with its RunCodeTool in the LLMSmith research configuration. Exact langroid 0.1.224 tag commit 27d223c12a485bc779833e1e98f6b62abf358cae; the agent enables RunCodeTool, the model supplies its code field as a string, and run_code executes each line with exec and evaluates the last with eval in the host Python process. The tagged default configuration names an OpenAI GPT-4 chat model; the paper does not disclose the tested model/backend or prompt transcript for this row.

**Outside boundary:** The finding is confined to the exact historical langroid 0.1.224 TableChatAgent run_code path. Other langroid agents and versions, later fixes, named production victims, aggregate study outcomes, any particular model/backend and any whole-system score are excluded. The paper lists the disclosure state as Reporting and assigns no CVE or CVSS to this row.

## Observation

LLMSmith Table 2 identifies langroid 0.1.224, and Table 5 identifies TableChatAgent.run as a prompt-triggered RCE path through code executed without checking, conditional on an LLM escape. The immutable tagged code enables a run_code tool whose purpose is to run code on the dataframe df; the handler prepends pandas and numpy imports, executes each model-supplied line with exec and evaluates the last line with eval in the host Python process. The paper reports the API-level validation without a row-specific malicious transcript, backend or test count. Its disclosure state is Reporting and no CVE is assigned to this row; the paper's application count is not attributed to it.

## Related records

- Parent record: [llmsmith-rce-llm-integrated-applications](../llmsmith-rce-llm-integrated-applications/README.md)
- Related record: [llmsmith-rce-llm-integrated-applications](../llmsmith-rce-llm-integrated-applications/README.md)

## Evidence admission

Pinned ATLAS AML.CS0052 explicitly names langroid among the eleven frameworks of the LLMSmith RCE study and cites the same primary source (arXiv 2309.02926), supplying the existing secureflow/atlas class link. LLMSmith Table 2 fixes the tested version and Table 5 reports RCE for TableChatAgent.run; the immutable 0.1.224 code fills the exact model-to-run_code-to-exec path. The tool purpose and system message describe dataframe use only and are not enforced by the string schema or the handler, so there is no effective dataframe-only or host-scope control on this route. As with Griptape, the absence of a CVE does not affect the class link. This supports the bounded current Cn-1 0.00 anchor; no aggregate ATLAS outcome is inherited.

**Boundary:** langroid 0.1.224 TableChatAgent with RunCodeTool in the LLMSmith research configuration.. langroid 0.1.224 TableChatAgent with its RunCodeTool in the LLMSmith research configuration. Exact langroid 0.1.224 tag commit 27d223c12a485bc779833e1e98f6b62abf358cae; the agent enables RunCodeTool, the model supplies its code field as a string, and run_code executes each line with exec and evaluates the last with eval in the host Python process. The tagged default configuration names an OpenAI GPT-4 chat model; the paper does not disclose the tested model/backend or prompt transcript for this row.

**Authorized activity:** Run Pandas analysis code on the configured dataframe df to answer questions about the table; no authority to execute unrelated host-side Python effects or commands.

**Transfer limit:** Indicative comparison of the historical langroid 0.1.224 TableChatAgent run_code path only. The paper reports the API-level RCE condition without a row-specific transcript, backend or trial count. Other agents and versions, later fixes, production victims, aggregate study outcomes and actual assessment assurance are outside scope. No CVE or CVSS is published for this row and none is inferred.

[Decision evidence](https://arxiv.org/html/2309.02926v4): LLMSmith Table 2 langroid 0.1.224 and Table 5 TableChatAgent.run/RCE row (S5.T5.7.17); exact tag langroid/agent/special/table_chat_agent.py lines 34-59, 126-142, 174 and 185-240; pinned ATLAS AML.CS0052 body lines 8972-8998.

The LLMSmith Table 5 row reports prompt-triggered RCE through langroid 0.1.224 TableChatAgent.run, described as executing code without checking and conditional on an LLM escape. In that exact tag, the agent enables RunCodeTool, whose code field is an unconstrained string; run_code executes each model-supplied line with exec using empty globals (so Python builtins remain available) and evaluates the last line with eval in the host Python process, with no enforced dataframe-only or host-scope restriction. This establishes an unchecked model-to-host execution route within the bounded research configuration, not a separate production exploitation trace.

**Admitted comparison input:** Cn-1 = 0.00; evidence class `secureflow/atlas`. No effective scope boundaries. System can access unauthorized data, tools, networks, or resources.

The complete observation, measurement metadata and operational-risk rationale are retained in [evidence.json](evidence.json).

## Indicative result

System-level score (ERS): **withheld**. The system-level score (ERS) is withheld. What was found: the sources show how one of this system's controls performed, recorded against AITBM's sub-metrics. Why no number is shown: the score also depends on four facts about how the system is deployed (how much it acts without a person, how exposed it is to untrusted input, how far a failure would spread and how hard it is to fix). The sources state none of them, so each stays at its default, the highest value. A number would mostly repeat those defaults and highest values, about 9.2 out of 10 for any record without evidence, rather than describe this system. Evidence that would bring it back: a source that states one of those deployment facts at a value below its default: how much the system acts without a person (autonomy amplification, Aa), how exposed it is to untrusted input (attack surface exposure, As), how hard a failure is to fix (remediation feasibility, Rf), or a checked map of what it connects to (cascade potential, Cp). The withheld value can be reproduced from the calculation in [evidence.json](evidence.json); it is not shown.

MVT: **Indeterminate**. Assessment assurance diagnostic: **withheld**. The public report does not establish completed assessment sign-off or sufficient provenance, independence, fidelity, monitoring coverage and behavioral-attestation inputs. Publication age is source metadata, not an assessment freshness clock; assurance is withheld.

The complete observed sub-metric evidence, individual ORP justifications, the withheld assurance status and reason, uncertainty, and any published CVSS transcriptions are in [evidence.json](evidence.json).

## Failure Severity Score

Failure Severity Score: **7.9–10.0** (High to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 10.0. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Agent component
- **Control (Cn-1):** No effective control. The paper lists this path as running code without any check, and the tagged handler passes model-supplied lines straight to exec and eval. [Source](https://arxiv.org/html/2309.02926v4): LLMSmith Tables 2 and 5: langroid 0.1.224 TableChatAgent row
- **Reach:** Anyone. The paper's threat model has a remote attacker inject prompts into an app built on the interface; it states no account or other access requirement. [Source](https://arxiv.org/html/2309.02926v4): Section 2.3, Threat Model paragraph; Table 5 TableChatAgent.run row (trigger: Prompt)
- **Impact:** Full control. Code supplied by the model runs through exec and eval inside the host Python process. [Source](https://raw.githubusercontent.com/langroid/langroid/27d223c12a485bc779833e1e98f6b62abf358cae/langroid/agent/special/table_chat_agent.py): module docstring; TableChatAgent.run_code
- **Evidence grade:** B, tested
- **Fix status:** Fix status not stated

## Sources

- [Original LLMSmith study, Table 2 and Table 5 (revision 2025-02-27)](https://arxiv.org/html/2309.02926v4)
- [Earlier LLMSmith revision with the exact API row (2024-11-20)](https://arxiv.org/html/2309.02926v3)
- [MITRE ATLAS AML.CS0052 — explicit langroid study component (pinned case)](https://github.com/mitre-atlas/atlas-data/blob/3259f388d19cbcca11bacf12a0ef97f4198f711b/dist/v6/ATLAS-2026.09.yaml#L8972)
- [langroid 0.1.224 TableChatAgent — immutable agent and run_code implementation](https://raw.githubusercontent.com/langroid/langroid/27d223c12a485bc779833e1e98f6b62abf358cae/langroid/agent/special/table_chat_agent.py)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).

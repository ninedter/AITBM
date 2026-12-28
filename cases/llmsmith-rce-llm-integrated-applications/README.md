# LLMSmith: RCE Vulnerabilities in LLM-Integrated Applications

**Date:** 2026-08-06

**Purpose:** Public evidence and assessment boundary

**Status:** context

## Scope

**Assessed system:** No deployment assessed.

**Outside boundary:** No system-specific AITBM assessment is inferred from this attack flow.

## Observation

The LLMSmith researchers cataloged code-execution and file-access weaknesses in multiple LLM application frameworks. They demonstrated exploit paths in research targets and identified internet-facing applications built with the affected software. The paper does not establish that every exposed application was compromised.

## Related records

- Related record: [langchain-dataframe-agent-unchecked-code-cve-2023-39659](../langchain-dataframe-agent-unchecked-code-cve-2023-39659/README.md)
- Related record: [langchain-palchain-unchecked-code-cve-2023-36095](../langchain-palchain-unchecked-code-cve-2023-36095/README.md)
- Related record: [llamaindex-pandasqueryengine-code-cve-2023-39662](../llamaindex-pandasqueryengine-code-cve-2023-39662/README.md)
- Related record: [griptape-calculator-code-cve-2024-25835](../griptape-calculator-code-cve-2024-25835/README.md)
- Related record: [lagent-pythoninterpreter-code-cve-2024-25834](../lagent-pythoninterpreter-code-cve-2024-25834/README.md)
- Related record: [langroid-tablechatagent-unchecked-code](../langroid-tablechatagent-unchecked-code/README.md)
- Related record: [metagpt-treeofthought-code-cve-2024-5454](../metagpt-treeofthought-code-cve-2024-5454/README.md)
- Related record: [metagpt-datainterpreter-unchecked-code](../metagpt-datainterpreter-unchecked-code/README.md)
- Related record: [vanna-ask-generated-code-cve-2024-5826](../vanna-ask-generated-code-cve-2024-5826/README.md)

## Scoring disposition

LLMSmith lists 20 rows across ten of the eleven frameworks it studied, combining distinct products, APIs, triggers, and several shared-CVE rows. Nine versioned prompt-to-code paths have separate child records: eight carry bounded scores and one (MetaGPT DataInterpreter) remains analysis pending because its tested build cannot be pinned. The LangChain create_csv_agent and create_spark_dataframe_agent rows share CVE-2023-39659 with the scored create_pandas_dataframe_agent child but are not assessed, and the nine remaining rows, in eight CVE-distinct groups, have no child record. No aggregate ERS is valid.

No ERS or MVT result is assigned.

## Failure Severity Score

**Not rated:** Several products. The study lists twenty vulnerabilities in ten of the eleven frameworks it examined, with different products, interfaces and triggers, so no single product failure is described on its own here.

## Sources

- [AIDEFEND SecureFlow — LLMSmith: RCE Vulnerabilities in LLM-Integrated Applications](https://aidefendlabs.com/en/secureflow/?flow=atlas-aml-cs0052-llmsmith-rce-llm-integrated-applications)
- [MITRE ATLAS case study AML.CS0052](https://github.com/mitre-atlas/atlas-data/blob/3259f388d19cbcca11bacf12a0ef97f4198f711b/dist/v6/ATLAS-2026.09.yaml#L8972)
- [Demystifying RCE Vulnerabilities in LLM-Integrated Apps (arxiv.org)](https://arxiv.org/abs/2309.02926)
- [LLMSmith Website (sites.google.com)](https://sites.google.com/view/llmsmith)
- [Original LLMSmith full paper, revision 2025-02-27](https://arxiv.org/html/2309.02926v4)
- [LLMSmith paper, arXiv version 1 abstract (submitted 2023-09-06)](https://arxiv.org/abs/2309.02926v1)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights. Selected MITRE ATLAS catalog references: Copyright 2021-2026 MITRE, Apache License 2.0 (https://www.apache.org/licenses/LICENSE-2.0). References are selected and annotated; underlying third-party reports retain their own rights. MITRE ATLAS is a trademark of The MITRE Corporation. AIDEFEND Labs publications are linked as discovery or secondary references; their editorial narratives and attack-step descriptions are omitted.

See [material and third-party notices](../../methodology/third-party-notices.md).

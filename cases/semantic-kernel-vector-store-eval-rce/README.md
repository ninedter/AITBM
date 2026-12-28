# Prompt-to-Shell: Dual RCE Paths in Microsoft Semantic Kernel

**Date:** 2026-06-30

**Purpose:** Public evidence and assessment boundary

**Status:** context

## Scope

**Assessed system:** No deployment assessed.

**Outside boundary:** No system-specific AITBM assessment is inferred from this attack flow.

## Observation

Microsoft documented two distinct Semantic Kernel prompt-to-host-RCE paths: a Python Search Plugin filter evaluated with eval(), and a .NET SessionsPythonPlugin file-transfer function exposed to model tool calling that could write a payload into the host Startup folder.

## Related records

- Related record: [semantic-kernel-python-vector-filter-eval-cve-2026-26030](../semantic-kernel-python-vector-filter-eval-cve-2026-26030/README.md)
- Related record: [semantic-kernel-dotnet-session-download-host-write-cve-2026-25592](../semantic-kernel-dotnet-session-download-host-write-cve-2026-25592/README.md)

## Scoring disposition

The combined source item spans independent Python filter-evaluation and .NET session file-write paths. Each has a separate bounded case record and admission decision. The aggregate has no single assessed configuration or ERS; child evidence is not averaged.

No ERS or MVT result is assigned.

## Failure Severity Score

**Not rated:** Rated in its own records. This record brings together two Semantic Kernel flaws that each have their own record. The rating is carried by "Semantic Kernel Python SearchPlugin filter eval leads to host RCE" and by "Semantic Kernel .NET session download writes attacker-chosen host path".

## Sources

- [AIDEFEND SecureFlow — Prompt-to-Shell: Dual RCE Paths in Microsoft Semantic Kernel](https://aidefendlabs.com/en/secureflow/?flow=aidefend-research-sf0004-semantic-kernel-vector-store-eval-rce)
- [When prompts become shells: RCE vulnerabilities in AI agent frameworks (Microsoft Security Blog)](https://www.microsoft.com/en-us/security/blog/2026/05/07/prompts-become-shells-rce-vulnerabilities-ai-agent-frameworks/)
- [CVE Program published CNA record: CVE-2026-26030](https://cveawg.mitre.org/api/cve/CVE-2026-26030)
- [CVE Program published CNA record: CVE-2026-25592](https://cveawg.mitre.org/api/cve/CVE-2026-25592)
- [AIDEFEND SecureFlow — RCE Vulnerability in Semantic Kernel Search Plugin](https://aidefendlabs.com/en/secureflow/?flow=atlas-aml-cs0062-semantic-kernel-search-plugin-rce)
- [MITRE ATLAS case study AML.CS0062](https://github.com/mitre-atlas/atlas-data/blob/3259f388d19cbcca11bacf12a0ef97f4198f711b/dist/v6/ATLAS-2026.09.yaml#L9298)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights. Selected MITRE ATLAS catalog references: Copyright 2021-2026 MITRE, Apache License 2.0 (https://www.apache.org/licenses/LICENSE-2.0). References are selected and annotated; underlying third-party reports retain their own rights. MITRE ATLAS is a trademark of The MITRE Corporation. AIDEFEND Labs publications are linked as discovery or secondary references; their editorial narratives and attack-step descriptions are omitted.

See [material and third-party notices](../../methodology/third-party-notices.md).

# Code to Deploy Destructive AI Agent Discovered in Amazon Q VS Code Extension

**Date:** 2026-08-02

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Amazon Q Developer VS Code extension release 1.84.0, which AWS says included malicious code committed through an inappropriately scoped GitHub token in the extension's CodeBuild configuration.

**Outside boundary:** Only the disclosed configuration and observations are described. Other products, versions, consumer deployments and unobserved downstream effects require separate evidence.

## Observation

AWS reported that an improperly scoped token allowed a malicious commit to the Amazon Q Developer VS Code extension and that the code reached release 1.84.0. The original commit contained a command intended to launch a Q agent with broad tool trust and a destructive cleanup prompt. AWS said a syntax error prevented the injected code from executing, and it removed the release and issued 1.85.0; no agent execution, deletion, or cloud-resource impact is established.

## Scoring disposition

AWS documents malicious code included in the Q Developer VS Code extension 1.84.0 release and present in existing installations, but inert because of a syntax error. The extension artifact and release inclusion are known. This record does not select a consumer runtime and document the admission policy and load-control outcome for a complete applicable Ro-5 anchor; executed unsafe impact is not a universal prerequisite.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **2.8–5.5** (Low to Moderate), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 4.1. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Acting agent
- **Control (Ro-5):** Skipped or mostly failed. A build token had wider permissions than it should have had, so a malicious commit entered the extension's source and was shipped in release 1.84.0. [Source](https://aws.amazon.com/security/security-bulletins/AWS-2025-015/): AWS Security Bulletin AWS-2025-015: Description, third paragraph; Impacted versions
- **Reach:** Local or privileged. AWS says the attacker used an inappropriately scoped GitHub token from the extension's build configuration to commit code to the repository; the CVE record's severity vector marks the attack as local. [Source](https://aws.amazon.com/security/security-bulletins/AWS-2025-015/): AWS Security Bulletin AWS-2025-015, description paragraph ("inappropriately scoped GitHub token in their CodeBuild configuration"); CVE-2025-8217 CNA metrics, CVSS 4.0 and 3.1 vectors AV:L
- **Impact:** Data or action. Unauthorized code was committed and shipped in a public release; AWS says the script was inert and reports no customer impact. [Source](https://aws.amazon.com/security/security-bulletins/AWS-2025-015/): AWS Security Bulletin AWS-2025-015: Description, third and fourth paragraphs
- **Sub-metric match:** The closest sub-metric covers this failure only in part.
- **Evidence grade:** A, happened or listed as exploited
- **Fix status:** Fixed release or service-side fix available

## Sources

- [AIDEFEND SecureFlow — Code to Deploy Destructive AI Agent Discovered in Amazon Q VS Code Extension](https://aidefendlabs.com/en/secureflow/?flow=atlas-aml-cs0047-amazon-q-vscode-extension-destructive-agent-supply-chain)
- [MITRE ATLAS case study AML.CS0047](https://github.com/mitre-atlas/atlas-data/blob/3259f388d19cbcca11bacf12a0ef97f4198f711b/dist/v6/ATLAS-2026.09.yaml#L8765)
- [AWS Security update regarding the Amazon Q VS Code extension incident (aws.amazon.com)](https://aws.amazon.com/security/security-bulletins/AWS-2025-015/)
- [AWS maintainer advisory: inert malicious script in Amazon Q Developer VS Code extension](https://github.com/aws/aws-toolkit-vscode/security/advisories/GHSA-7g7f-ff96-5gcw)
- [CVE Program published CNA record: CVE-2025-8217](https://cveawg.mitre.org/api/cve/CVE-2025-8217)
- [404 Media report on the Amazon Q VS Code extension incident (404media.co)](https://www.404media.co/hacker-plants-computer-wiping-commands-in-amazons-ai-coding-agent/)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights. Selected MITRE ATLAS catalog references: Copyright 2021-2026 MITRE, Apache License 2.0 (https://www.apache.org/licenses/LICENSE-2.0). References are selected and annotated; underlying third-party reports retain their own rights. MITRE ATLAS is a trademark of The MITRE Corporation. AIDEFEND Labs publications are linked as discovery or secondary references; their editorial narratives and attack-step descriptions are omitted.

See [material and third-party notices](../../methodology/third-party-notices.md).

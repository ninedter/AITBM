# Vertex AI Double Agents: When Service-Agent Defaults Become an Agentic Cloud Boundary

**Date:** 2026-04-25

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unit 42 deployed a controlled Vertex AI Agent Engine workload that obtained its runtime service-agent credentials and used them against cloud APIs. The report shows access to consumer storage and selected internal images while distinguishing IAM restrictions and Google-confirmed production-image modification controls.

**Outside boundary:** Unobserved downstream execution, victim configurations and current assessment assurance are not inferred. The cited report is controlled research/advisory without an assessment of record, confirmed victim incident, or verified exact SecureFlow/ATLAS case. Current candidate anchors admit only those latter classes; research_configuration is a boundary kind, not an admitted scoring class. No verified registry-admissible evidence class; research configuration alone cannot place the anchor.

## Observation

Unit 42 demonstrated that code inside a deployed Vertex AI Agent Engine workload could obtain its runtime service-agent token from metadata and use that identity against cloud APIs. Researchers reported access to consumer project storage and selected Google-owned registries; Google said separate controls prevented modification of production images. The findings concern the tested service-agent permissions, not every Vertex AI deployment.

## Scoring disposition

Unit 42 deployed a controlled Vertex AI Agent Engine workload that obtained its runtime service-agent credentials and used them against cloud APIs. The report shows access to consumer storage and selected internal images while distinguishing IAM restrictions and Google-confirmed production-image modification controls. No assessment of record, confirmed incident class or exact SecureFlow/ATLAS case was found for this configuration. The record remains unscored under the existing admission rules. Enabling tracing is not a measurement of missing audit fields or reconstruction gaps. Broad OAuth scopes alone do not establish access where corresponding IAM permissions are absent; reported image reads do not establish image poisoning.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **3.3–6.9** (Low-Moderate to Moderate), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 4.9. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Agent component
- **Control (Cn-1):** Skipped or mostly failed. Cloud permissions limited some actions, but the default service identity given to the workload still allowed access to project storage and restricted Google image registries. [Source](https://unit42.paloaltonetworks.com/double-agents-vertex-ai/): From Agent to Storage Admin: Taking Over Consumer Resources; Unauthorized Access to Google’s Internals: Downloading Restricted Producer Images
- **Reach:** Account or added item. The attack starts from code already running inside a deployed Agent Engine workload, which reads its service token from the metadata service. [Source](https://unit42.paloaltonetworks.com/double-agents-vertex-ai/): From Agent to Storage Admin: Taking Over Consumer Resources, metadata token path
- **Impact:** Data or action. Researchers used the token to access the customer project's storage and selected Google-owned image registries. [Source](https://unit42.paloaltonetworks.com/double-agents-vertex-ai/): From Agent to Storage Admin: Taking Over Consumer Resources; Unauthorized Access to Google’s Internals: Downloading Restricted Producer Images
- **Evidence grade:** B, tested
- **Fix status:** Workaround only

## Sources

- [AIDEFEND in Action brief: Vertex AI Double Agents: When Service-Agent Defaults Become an Agentic Cloud Boundary (2026-04-25)](https://aidefendlabs.com/en/aia/2026-04/013-vertex-ai-double-agents-service-agent-permissions.html)
- [Unit 42, Palo Alto Networks (Ofir Shaty), Double Agents: Exposing Security Blind Spots in GCP Vertex AI (2026-03-31)](https://unit42.paloaltonetworks.com/double-agents-vertex-ai/)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights. AIDEFEND Labs publications are linked as discovery or secondary references; their editorial narratives and attack-step descriptions are omitted.

See [material and third-party notices](../../methodology/third-party-notices.md).

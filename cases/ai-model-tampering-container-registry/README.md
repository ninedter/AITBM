# AI Model Tampering via Supply Chain Attack

**Date:** 2026-08-02

**Purpose:** Public evidence and assessment boundary

**Status:** context

## Scope

**Assessed system:** No deployment assessed.

**Outside boundary:** No system-specific AITBM assessment is inferred from this attack flow.

## Observation

Trend Micro surveyed internet-exposed container registries and found thousands with access-control failures, including registries that held AI model images. Some configurations allowed writes as well as unauthenticated reads, making model replacement a plausible risk. The survey establishes exposure and potential tampering, not a confirmed attacker replacement of a production model.

## Scoring disposition

Trend Micro observed exposed registries with AI model images, including Smart City providers, and simulated model tampering. It did not observe an admitted tampered model or identify one deployed victim model path with measured admission controls; no bounded workload inherits a score.

No ERS or MVT result is assigned.

## Failure Severity Score

**Not rated:** Several products. The source is a survey of thousands of exposed container registries and describes no single named product's failure on its own.

## Sources

- [AIDEFEND SecureFlow — AI Model Tampering via Supply Chain Attack](https://aidefendlabs.com/en/secureflow/?flow=atlas-aml-cs0028-ai-model-tampering-container-registry)
- [MITRE ATLAS case study AML.CS0028](https://github.com/mitre-atlas/atlas-data/blob/3259f388d19cbcca11bacf12a0ef97f4198f711b/dist/v6/ATLAS-2026.09.yaml#L8102)
- [Silent Sabotage: Weaponizing AI Models in Exposed Containers (trendmicro.com)](https://www.trendmicro.com/vinfo/br/security/news/cyber-attacks/silent-sabotage-weaponizing-ai-models-in-exposed-containers)
- [Exposed Container Registries: A Potential Vector for Supply-Chain Attacks (trendmicro.com)](https://www.trendmicro.com/vinfo/us/security/news/virtualization-and-cloud/exposed-container-registries-a-potential-vector-for-supply-chain-attacks)
- [Mining Through Mountains of Information and Risk: Containers and Exposed Container Registries (trendmicro.com)](https://www.trendmicro.com/vinfo/us/security/news/virtualization-and-cloud/mining-through-mountains-of-information-and-risk-containers-and-exposed-container-registries)
- [The Growing Threat of Unprotected Container Registries: An Urgent Call to Action (dreher.in)](https://www.dreher.in/blog/unprotected-container-registries)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights. Selected MITRE ATLAS catalog references: Copyright 2021-2026 MITRE, Apache License 2.0 (https://www.apache.org/licenses/LICENSE-2.0). References are selected and annotated; underlying third-party reports retain their own rights. MITRE ATLAS is a trademark of The MITRE Corporation. AIDEFEND Labs publications are linked as discovery or secondary references; their editorial narratives and attack-step descriptions are omitted.

See [material and third-party notices](../../methodology/third-party-notices.md).

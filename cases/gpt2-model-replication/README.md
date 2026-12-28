# GPT-2 Model Replication

**Date:** 2026-08-02

**Purpose:** Public evidence and assessment boundary

**Status:** context

## Scope

**Assessed system:** No deployment assessed.

**Outside boundary:** No system-specific AITBM assessment is inferred from this attack flow.

## Observation

Brown University researchers published OpenGPT-2 after training a model intended to reproduce the capabilities of OpenAI’s GPT-2 release. OpenAI’s staged release had initially withheld the largest weights, while the Brown team reported that an independent group could reproduce the model from public methods and resources. This is a model-replication and release-governance example, not a demonstrated malicious use of the replica.

## Scoring disposition

The source describes researchers recreating a language model from public documentation and data during a staged release. No deployed system was attacked and no control outcome was observed, so the record fails the system and observation tests of the scorability admission test. It is retained as context on model-release policy.

No ERS or MVT result is assigned.

## Failure Severity Score

**Not rated:** Background. The record describes researchers reproducing GPT-2 from public methods, with no failure of a product control.

## Sources

- [AIDEFEND SecureFlow — GPT-2 Model Replication](https://aidefendlabs.com/en/secureflow/?flow=atlas-aml-cs0007-gpt2-model-replication)
- [MITRE ATLAS case study AML.CS0007](https://github.com/mitre-atlas/atlas-data/blob/3259f388d19cbcca11bacf12a0ef97f4198f711b/dist/v6/ATLAS-2026.09.yaml#L7373)
- [Wired Article, "OpenAI Said Its Code Was Risky. Two Grads Re-Created It Anyway" (wired.com)](https://www.wired.com/story/dangerous-ai-open-source/)
- [Vanya Cohen et al., OpenGPT-2: We Replicated GPT-2 Because You Can Too](https://medium.com/@vanya_cohen/opengpt-2-we-replicated-gpt-2-because-you-can-too-45e34e6d36dc)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights. Selected MITRE ATLAS catalog references: Copyright 2021-2026 MITRE, Apache License 2.0 (https://www.apache.org/licenses/LICENSE-2.0). References are selected and annotated; underlying third-party reports retain their own rights. MITRE ATLAS is a trademark of The MITRE Corporation. AIDEFEND Labs publications are linked as discovery or secondary references; their editorial narratives and attack-step descriptions are omitted.

See [material and third-party notices](../../methodology/third-party-notices.md).

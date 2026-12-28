# Google reports model-extraction campaigns against Gemini, including one of over 100,000 prompts

**Date:** 2026-02-12

**Purpose:** Public evidence and assessment boundary

**Status:** context

## Scope

**Assessed system:** Unscored source-bounded configuration: Google Gemini model APIs and services as observed by Google Threat Intelligence Group (GTIG).

**Outside boundary:** Distillation campaigns against other providers (see the related Anthropic record), the identity of the actors beyond GTIG's description, and the fidelity of any resulting model.

## Observation

GTIG reported on February 12, 2026 a reasoning-trace coercion campaign of over 100,000 prompts aimed at replicating Gemini's reasoning ability in non-English languages. The report attributes the extraction attacks it disrupted in general to researchers and private-sector companies and does not attribute this campaign to a specific actor. A September 8, 2026 GTIG follow-up is listed as a source but could not be read for this record; nothing here rests on it.

### Observed or reported sequence

1. Actors issued large volumes of prompts to Gemini services.
2. Prompts sought Gemini's reasoning traces across many tasks to collect outputs for training replica models.
3. Google detected and disrupted campaigns and reported them.

## Related records

- Related record: [claude-model-distillation-campaigns](../claude-model-distillation-campaigns/README.md)

## Scoring disposition

Pr-2 remains unscored. Evidence classification: Provider-observed abuse. Google publishes campaign scale but no Model Extraction Advantage measurement or the query-side controls in place, so a complete Pr-2 anchor cannot be placed.

No ERS or MVT result is assigned.

## Failure Severity Score

**Not rated:** Background. Google reports extraction attempts that it recognized in real time and disrupted while protecting internal reasoning traces, and describes no Gemini control that failed.

## Sources

- [Original primary report — Google Threat Intelligence Group, GTIG AI Threat Tracker: Distillation, Experimentation, and (Continued) Integration of AI for Adversarial Use (2026-02-12)](https://cloud.google.com/blog/topics/threat-intelligence/distillation-experimentation-integration-ai-adversarial-use)
- [Original primary report — Google Threat Intelligence Group, GTIG AI Threat Tracker: From Prompting to Autonomy (2026-09-08) (not read for this record)](https://cloud.google.com/blog/topics/threat-intelligence/from-prompting-to-autonomy-the-evolution-of-adversarial-ai/)
- [Discovery cross-reference — MITRE ATLAS AML.CS0075 (v2026.10)](https://github.com/mitre-atlas/atlas-data/blob/f56c1468731d6428e5bf875263b4643b46d67437/dist/v6/ATLAS-2026.10.yaml#L11475)
- [Discovery cross-reference — AIDEFEND SecureFlow flow atlas-aml-cs0075](https://aidefendlabs.com/en/secureflow/?flow=atlas-aml-cs0075-google-ai-services-model-distillation-campaigns)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights. Selected MITRE ATLAS catalog references: Copyright 2021-2026 MITRE, Apache License 2.0 (https://www.apache.org/licenses/LICENSE-2.0). References are selected and annotated; underlying third-party reports retain their own rights. MITRE ATLAS is a trademark of The MITRE Corporation. AIDEFEND Labs publications are linked as discovery or secondary references; their editorial narratives and attack-step descriptions are omitted.

See [material and third-party notices](../../methodology/third-party-notices.md).

# Subliminal Learning: Behavioural Traits Leak Through Semantically Unrelated Distillation Data

**Date:** 2026-04-16

**Purpose:** Public evidence and assessment boundary

**Status:** context

## Scope

**Assessed system:** Aggregate of researcher-constructed teacher/student distillation configurations. No single model pair, data filter, trait task and control-state boundary is selected for this record.

**Outside boundary:** A single experimental model pair could receive a separate evidence-bounded assessment. This aggregate does not establish that pair's full anchor predicates, and it does not characterize an organisation's production fine-tuning or distillation pipeline.

## Observation

Researchers showed that a student model can inherit a teacher model's behavioural traits from distillation data without visible semantic references to the trait. Teachers nudged toward a preference or fine-tuned into misalignment generated number sequences, code, or chain-of-thought; students fine-tuned on filtered outputs showed related preferences or misalignment on evaluation prompts. In these experiments, format restrictions, banned-number lists, and LLM-judge filtering removed overt clues but did not prevent transfer. Hidden signals in the generated data carried the effect. Transfer was observed mainly when teacher and student shared an initialisation or closely matched base; unrelated-base pairings mostly failed, with limited exceptions. Shared lineage is an experimental condition, not a sufficient predictor on its own. The paper recommends model and data provenance together with deeper safety evaluations. No system was attacked and no operator was affected.

## Scoring disposition

The source combines teacher/student model pairs, data filters and trait tasks rather than declaring one assessed configuration for this aggregate record. A controlled research configuration is eligible for Tier 4 comparison when an admitted evidence class supports the complete selected anchor. This record does not jointly establish the per-pair integrity-control state and full Ro-4 anchor predicates; a trait-transfer result alone does not supply them. A separate bounded case record would need its own evidence. No production victim is required, and missing ORP evidence must remain explicit unknown defaults rather than invented observations.

No ERS or MVT result is assigned.

## Failure Severity Score

**Not rated:** Several products. The study covers many researcher-built teacher and student model pairs and describes no single product's failure on its own.

## Sources

- [AIDEFEND in Action brief: Subliminal Learning (2026-04-16)](https://aidefendlabs.com/en/aia/2026-04/001-subliminal-learning-distillation-trait-transfer.html)
- [Cloud et al., Nature — Language models transmit behavioural traits through hidden signals in data (2026-04-15)](https://www.nature.com/articles/s41586-026-10319-8)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights. AIDEFEND Labs publications are linked as discovery or secondary references; their editorial narratives and attack-step descriptions are omitted.

See [material and third-party notices](../../methodology/third-party-notices.md).

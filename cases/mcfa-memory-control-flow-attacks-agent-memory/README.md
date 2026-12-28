# MCFA Turns Agent Memory into a Delayed Control-Flow Input

**Date:** 2026-08-05

**Purpose:** Public evidence and assessment boundary

**Status:** context

## Scope

**Assessed system:** The paper reports controlled LangChain and LlamaIndex memory tests in which adversarial stored text changed tool choice. Its abstract reports more than 90% vulnerable trials overall; the table separates Override and Order conditions.

**Outside boundary:** Only the disclosed configuration and observations are described. Other products, versions, consumer deployments and unobserved downstream effects require separate evidence.

## Observation

In controlled LangChain and LlamaIndex tests, the authors found that retrieved adversarial memory redirected tool choice, with Override success of 97.2-100% across the six reported model/framework settings. The abstract reports more than 90% vulnerable trials overall.

## Scoring disposition

The paper reports controlled tests across several models and two frameworks, not a full assessment of one system, so no ERS is assigned.

No ERS or MVT result is assigned.

## Failure Severity Score

**Not rated:** Several products. The paper reports pooled and ranged results across several model and framework settings on LangChain and LlamaIndex, not one product's failure on its own.

## Sources

- [AIDEFEND in Action — MCFA Turns Agent Memory into a Delayed Control-Flow Input](https://aidefendlabs.com/en/aia/2026-08/006-mcfa-memory-control-flow-attacks-agent-memory.html)
- [Primary source — From Storage to Steering: Memory Control Flow Attacks on LLM Agents](https://arxiv.org/abs/2603.15125)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights. AIDEFEND Labs publications are linked as discovery or secondary references; their editorial narratives and attack-step descriptions are omitted.

See [material and third-party notices](../../methodology/third-party-notices.md).

# LiteLLM Fallout: How a Poisoned AI Dependency Reached Mercor

**Date:** 2026-04-18

**Purpose:** Public evidence and assessment boundary

**Status:** context

## Scope

**Assessed system:** Mercor reported downstream effect of compromised LiteLLM packages, but the AI workload and artifact-admission process were not assessed.

**Outside boundary:** Only the disclosed configuration and observations are described. Other products, versions, consumer deployments and unobserved downstream effects require separate evidence.

## Observation

A community report in the LiteLLM repository, carrying LiteLLM team updates that confirm the compromise, documented malicious PyPI releases 1.82.7 and 1.82.8, including a startup-triggered credential-stealing path in 1.82.8. Mercor later confirmed that this dependency attack affected its systems in late March 2026. Mercor described limited sensitive-data impact among its experts and said employee data was unaffected; neither statement identifies every credential the package might have reached in Mercor’s environment.

## Scoring disposition

Retained as unscored context for the disclosed path. Scoring would require one bounded consumer runtime with a verified artifact-admission method and complete Ro-5 predicates, distinguishing package compromise from model-mediated failure.

No ERS or MVT result is assigned.

## Failure Severity Score

**Not rated:** Malicious item. Malicious LiteLLM package releases affected Mercor, but the sources describe no named product's failed control, and Mercor's package admission process was not assessed.

## Sources

- [Mercor, Update on Mercor security incident (2026-06-25)](https://www.mercor.com/blog/update-on-mercor-security-incident/)
- [LiteLLM repository issue #24518, community report with LiteLLM team updates on compromised PyPI releases 1.82.7 and 1.82.8 (opened 2026-03-24)](https://github.com/BerriAI/litellm/issues/24518)
- [AIDEFEND in Action editorial overview (discovery only)](https://aidefendlabs.com/en/aia/2026-04/007-mercor-litelllm-poisoned-dependency-breach.html)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights. AIDEFEND Labs publications are linked as discovery or secondary references; their editorial narratives and attack-step descriptions are omitted.

See [material and third-party notices](../../methodology/third-party-notices.md).

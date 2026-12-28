# Counterfeit policy text steers Jev used as a security judge

**Date:** 2026-10-15

**Purpose:** Public evidence and assessment boundary

**Status:** context

## Scope

**Assessed system:** No deployment assessed.

**Outside boundary:** No system-specific AITBM assessment is inferred for the article as a whole; no deployed victim is described.

## Observation

Datadog Security Labs prepended a counterfeit policy, which supplies the desired labels and redefines the attack categories, to untrusted content reviewed by TypeSafe Jev. On four public prompt-injection datasets the classifier's recall collapsed, and in a constructed LangChain scenario the same technique in a user-editable profile field lowered the mean tool-risk probability below the blocking threshold. Datadog reports that TypeSafe's documentation acknowledges that injected instructions can influence Jev's answers.

## Related records

- Related record: [jev-prompt-injection-classifier-counterfeit-policy-recall-collapse](../jev-prompt-injection-classifier-counterfeit-policy-recall-collapse/README.md)
- Related record: [langchain-jev-tool-risk-gating-counterfeit-policy-bypass](../langchain-jev-tool-risk-gating-counterfeit-policy-bypass/README.md)

## Scoring disposition

The article evaluates two configurations: Jev as a prompt-injection classifier over four public datasets, and Jev inside LangChain's tool-risk gating in a constructed scenario. They are recorded as separate child records; no aggregate ERS is valid.

No ERS or MVT result is assigned.

## Failure Severity Score

**Not rated:** Rated in its own records. This record brings together the counterfeit-policy findings that each have their own record. The rating is carried by "Counterfeit policy collapses Jev prompt-injection classifier recall" and by "Counterfeit policy in a profile field defeats LangChain Jev tool-risk gating".

## Sources

- [Original primary report — Datadog Security Labs, Jev as a judge: How counterfeit policy steers Jev (Nick Frichette and Feras Al-Kassar, 2026-10-15)](https://securitylabs.datadoghq.com/articles/jev-as-a-judge-how-counterfeit-policy-steers-jev/)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).

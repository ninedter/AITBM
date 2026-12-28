# PromptMink: Malicious Packages Built to Persuade AI Coding Agents

**Date:** 2026-05-08

**Purpose:** Public evidence and assessment boundary

**Status:** context

## Scope

**Assessed system:** ReversingLabs reported malicious packages and one crypto-agent repository dependency commit, with AI persuasion inferred from surrounding repository context.

**Outside boundary:** Only the disclosed configuration and observations are described. Other products, versions, consumer deployments and unobserved downstream effects require separate evidence.

## Observation

ReversingLabs reports malicious PromptMink package variants and a crypto-project dependency commit coauthored by an AI model. The report infers that package descriptions may have influenced AI selection; the named project’s execution, data loss and control state need separate corroboration.

## Scoring disposition

Verified AI assistant decision trace linking untrusted instructions to dependency choice and full current control anchor; a co-authored commit is insufficient.

No ERS or MVT result is assigned.

## Failure Severity Score

**Not rated:** Malicious item. The report describes malicious packages and one AI-coauthored dependency commit, but does not describe a named product's control failing.

## Sources

- [Primary source — Claude adds malware to crypto agent (2026-04-29)](https://www.reversinglabs.com/blog/claude-promptmink-malware-crypto)
- [AIDEFEND in Action — PromptMink: Malicious Packages Built to Persuade AI Coding Agents](https://aidefendlabs.com/en/aia/2026-05/003-promptmink-ai-coding-agent-malicious-dependencies.html)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights. AIDEFEND Labs publications are linked as discovery or secondary references; their editorial narratives and attack-step descriptions are omitted.

See [material and third-party notices](../../methodology/third-party-notices.md).

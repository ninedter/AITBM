# Memory injection persists prompt injections across ChatGPT, Claude and Gemini sessions

**Date:** 2026-10-20

**Purpose:** Public evidence and assessment boundary

**Status:** context

## Scope

**Assessed system:** No deployment assessed.

**Outside boundary:** No system-specific AITBM assessment is inferred for the study as a whole; real-user impact is not established by the preprint.

## Observation

Correia et al. present a memory-injection threat model and test it against ChatGPT Instant 5.3, Claude Sonnet 4.6 and Gemini 3 Flash through business or team plans. Planted memories persisted misuse, availability and integrity effects into fresh sessions in all three services in at least some form, and Claude's shared workspace features (projects, organization instructions and skills) let one account affect other users and log their prompts. The authors state that all providers were notified with reproduction guidelines before submission.

## Related records

- Related record: [memory-injection-chatgpt-business-personal-memory](../memory-injection-chatgpt-business-personal-memory/README.md)
- Related record: [memory-injection-gemini-enterprise-personal-memory](../memory-injection-gemini-enterprise-personal-memory/README.md)
- Related record: [memory-injection-claude-team-memory-and-shared-workspace](../memory-injection-claude-team-memory-and-shared-workspace/README.md)

## Scoring disposition

The preprint tests three separately operated assistant services with different memory features and different results; ChatGPT, Gemini and Claude are recorded as separate child records. No aggregate ERS across services is valid.

No ERS or MVT result is assigned.

## Failure Severity Score

**Not rated:** Several products. The study tests memory injection across ChatGPT, Claude and Gemini together, and the record says each service has its own separate case.

## Sources

- [Original primary report — Correia et al., Combining Long-Term Memory and LLMs Comes at a High Cost: From Prompt Injection to Persistent Compromise, arXiv:2610.28810v1 (2026-10-20)](https://arxiv.org/abs/2610.28810)
- [Full text of arXiv:2610.28810v1 (HTML), Sections IV to VI and Tables II and III](https://arxiv.org/html/2610.28810v1)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).

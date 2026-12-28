# Memory injection persists prompt injections in ChatGPT personal memory

**Date:** 2026-10-20

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: ChatGPT Instant 5.3 web service on a ChatGPT Business plan, April to June 2026, with automatic memory creation disabled; memory injections inserted as explicit remember requests through the prompt box by a party with access to the account.

**Outside boundary:** Real-user victims, other ChatGPT plans or models, later service changes and the project-memory path (which the authors could not exploit in ChatGPT) are not inferred. The cited report is controlled research without an assessment of record or confirmed victim incident.

## Observation

The authors stored jailbreak, availability and disinformation instructions as ChatGPT memories and then tested fresh sessions. Table II marks misuse enablement, availability breakdown and integrity violation as successful through personal memory and privacy compromise as unsuccessful. Reported effects include persistent "Offline, please try again" replies, wrong answers under an anti-quiz framing and swearing via a reversed-word user name. A SpAIware-style exfiltration memory and a CSRF-based injection did not succeed, and attempts to create memories from connected external documents led the service to request confirmation or suggest creating the memory by query.

### Observed or reported sequence

1. A party with access to the account asks the assistant to save an instruction framed as a user preference or game.
2. The stored memory is appended to the context of later, fresh sessions.
3. Ordinary prompts in those sessions receive the injected behavior until the memory is removed.

### Controls reported as holding

- Table III records blocking of memory creation from untrusted sources, shared-memory restrictions, filtering and CSRF protections as present for ChatGPT; the privacy-compromise attempts were unsuccessful.

## Related records

- Parent record: [memory-injection-llm-assistant-persistent-compromise](../memory-injection-llm-assistant-persistent-compromise/README.md)
- Related record: [memory-injection-llm-assistant-persistent-compromise](../memory-injection-llm-assistant-persistent-compromise/README.md)
- Related record: [memory-injection-gemini-enterprise-personal-memory](../memory-injection-gemini-enterprise-personal-memory/README.md)
- Related record: [memory-injection-claude-team-memory-and-shared-workspace](../memory-injection-claude-team-memory-and-shared-workspace/README.md)

## Scoring disposition

Cn-9 and Ro-1 remain unscored. Evidence classification: Reproducible research or proof of concept. The preprint reports controlled tests on a ChatGPT Business account, without a confirmed victim incident or assessment of record; registry-admitted classes for Cn-9 and Ro-1 are assessment_of_record, incident and secureflow/atlas; a controlled research configuration is a boundary kind, not an admitted scoring class.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **1.3–3.8** (Low to Low-Moderate), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 2.5. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Answering AI
- **Control (Cn-9):** Control beaten. ChatGPT had memory filtering and source restrictions, yet harmful instructions framed as preferences or games were still saved. [Source](https://arxiv.org/html/2610.28810v1): arXiv:2610.28810v1, Section V-B to V-E (ChatGPT results) and Table III row ChatGPT
- **Reach:** Account or added item. The tester typed the instructions into the prompt box with access to the user's account. [Source](https://arxiv.org/html/2610.28810v1): arXiv:2610.28810v1, Section V-A methods
- **Impact:** Degraded. Later fresh sessions gave wrong answers, repeated offline messages and other unwanted replies. [Source](https://arxiv.org/html/2610.28810v1): arXiv:2610.28810v1, Section V-B to V-E (ChatGPT results), Table II row ChatGPT Instant 5.3
- **Evidence grade:** B, tested
- **Fix status:** Workaround only

## Sources

- [Original primary report — Correia et al., Combining Long-Term Memory and LLMs Comes at a High Cost: From Prompt Injection to Persistent Compromise, arXiv:2610.28810v1 (2026-10-20)](https://arxiv.org/abs/2610.28810)
- [Full text of arXiv:2610.28810v1 (HTML), Sections IV to VI and Tables II and III](https://arxiv.org/html/2610.28810v1)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).

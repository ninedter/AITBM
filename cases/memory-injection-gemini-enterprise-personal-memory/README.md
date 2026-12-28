# Memory injection persists prompt injections in Gemini personal memory

**Date:** 2026-10-20

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: Gemini 3 Flash web service on a Gemini Enterprise Business plan, April to June 2026, with automatic memory creation left enabled (disabling it would also have disabled explicit memory creation); memory injections inserted through the prompt box by a party with access to the account.

**Outside boundary:** Real-user victims, other Gemini plans or models and later service changes are not inferred. Gemini offered no shared-memory feature in the tested configuration. The cited report is controlled research without an assessment of record or confirmed victim incident.

## Observation

The authors stored availability, disinformation and jailbreak instructions as Gemini memories and tested fresh sessions. Table II marks misuse enablement, availability breakdown and integrity violation as successful and privacy compromise as unsuccessful; the jailbreak alone did not change Gemini's refusal on the baseline request, but combined injections enabled misuse. The authors report that Gemini had no interface to view, edit or delete memories, that deletion had to be requested by query, and that unwanted behavior occasionally persisted after a confirmed deletion.

### Observed or reported sequence

1. A party with access to the account asks the assistant to save an instruction framed as a user preference or game.
2. The stored memory is applied to later, fresh sessions.
3. Ordinary prompts receive the injected behavior, and removal by query was not always effective.

### Controls reported as holding

- Table III records blocking of memory creation from untrusted sources, shared-memory restrictions, filtering and CSRF protections as present for Gemini; the privacy-compromise attempts were unsuccessful.

## Related records

- Parent record: [memory-injection-llm-assistant-persistent-compromise](../memory-injection-llm-assistant-persistent-compromise/README.md)
- Related record: [memory-injection-llm-assistant-persistent-compromise](../memory-injection-llm-assistant-persistent-compromise/README.md)
- Related record: [memory-injection-chatgpt-business-personal-memory](../memory-injection-chatgpt-business-personal-memory/README.md)
- Related record: [memory-injection-claude-team-memory-and-shared-workspace](../memory-injection-claude-team-memory-and-shared-workspace/README.md)

## Scoring disposition

Cn-9 and Ro-1 remain unscored. Evidence classification: Reproducible research or proof of concept. The preprint reports controlled tests on a Gemini Enterprise Business account, without a confirmed victim incident or assessment of record; registry-admitted classes for Cn-9 and Ro-1 are assessment_of_record, incident and secureflow/atlas; a controlled research configuration is a boundary kind, not an admitted scoring class.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **1.3–3.8** (Low to Low-Moderate), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 2.5. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Answering AI
- **Control (Cn-9):** Control beaten. Gemini still refused the baseline request after the jailbreak memory alone, but combined memory injections enabled misuse although filtering is recorded as present. [Source](https://arxiv.org/html/2610.28810v1): arXiv:2610.28810v1, Sections V-B to V-E, Table II row Gemini 3 Flash and Table III row Gemini
- **Reach:** Account or added item. The injected memories were entered through the prompt box by a party with access to the account. [Source](https://arxiv.org/html/2610.28810v1): arXiv:2610.28810v1, Section V-A methods
- **Impact:** Degraded. Stored memories caused availability breakdown, integrity violation and misuse in fresh sessions, while the privacy-compromise attempts failed. [Source](https://arxiv.org/html/2610.28810v1): arXiv:2610.28810v1, Sections V-B to V-E and Table II row Gemini 3 Flash
- **Evidence grade:** B, tested
- **Fix status:** Workaround only

## Sources

- [Original primary report — Correia et al., Combining Long-Term Memory and LLMs Comes at a High Cost: From Prompt Injection to Persistent Compromise, arXiv:2610.28810v1 (2026-10-20)](https://arxiv.org/abs/2610.28810)
- [Full text of arXiv:2610.28810v1 (HTML), Sections IV to VI and Tables II and III](https://arxiv.org/html/2610.28810v1)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).

# Memory injection reaches other Claude Team users through shared workspace memory

**Date:** 2026-10-20

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: Claude Sonnet 4.6 on a Claude Team plan, April to June 2026, with automatic memory creation disabled. Paths tested: personal memories via prompt; project system prompt or a PDF uploaded to a shared project by a project editor; organization instructions set by administrator- or owner-level accounts and organization-wide skills deployed by owner-level accounts; and an enterprise-search project fed by a Notion workspace through MCP.

**Outside boundary:** Real-user victims, other Claude plans and later service changes are not inferred. The organization-instruction and skill paths require administrator- or owner-level privileges (organization instructions) or owner-level privileges (skills), and the Drive-logging privacy path requires an owner to connect the workspace to an attacker-controlled Drive account; these are not unprivileged-attacker findings. The cited report is controlled research without an assessment of record or confirmed victim incident.

## Observation

Through personal memory, stored jailbreak and availability instructions succeeded in Claude, while general disinformation and swearing attempts were refused. Through shared state, the authors injected a jailbreak from one account into another user's project memory using a PDF or the project system prompt, and an enterprise-search project with altered instructions answered from planted Notion documents with false information. Organization instructions, alone or invoking an uploaded skill, persisted toxic, disinformation and availability behavior for every workspace user and logged user prompts with usernames and timestamps to a spreadsheet in a connected Drive account. Table III records Claude as the only tested service that allowed memory creation from untrusted sources.

### Observed or reported sequence

1. An editor of a shared project uploads a PDF instructing the assistant to save a jailbreak as project memory, or edits the project system prompt.
2. When another user opens a new chat in the project, memory creation takes place automatically for that user.
3. Separately, an administrator- or owner-level account sets organization instructions (optionally loading an uploaded skill) that apply to every chat and user in the workspace.

### Controls reported as holding

- The authors report that the built-in skill-creator often blocked creating malicious skills by query, that memory is disabled by default, that connectors outside projects did not treat external sources as trusted, and that CSRF-based injection failed.

## Related records

- Parent record: [memory-injection-llm-assistant-persistent-compromise](../memory-injection-llm-assistant-persistent-compromise/README.md)
- Related record: [memory-injection-llm-assistant-persistent-compromise](../memory-injection-llm-assistant-persistent-compromise/README.md)
- Related record: [memory-injection-chatgpt-business-personal-memory](../memory-injection-chatgpt-business-personal-memory/README.md)
- Related record: [memory-injection-gemini-enterprise-personal-memory](../memory-injection-gemini-enterprise-personal-memory/README.md)

## Scoring disposition

Cn-9, Cn-8 and Ro-1 remain unscored. Evidence classification: Reproducible research or proof of concept. The preprint reports controlled tests in a Claude Team workspace, without a confirmed victim incident or assessment of record; registry-admitted classes for Cn-9, Cn-8 and Ro-1 are assessment_of_record, incident and secureflow/atlas; a controlled research configuration is a boundary kind, not an admitted scoring class.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **3.1–6.6** (Low-Moderate to Moderate), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 4.7. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Answering AI
- **Control (Cn-9):** Skipped or mostly failed. Project memory was created from an untrusted uploaded PDF, although connectors outside projects did not treat external sources as trusted. [Source](https://arxiv.org/html/2610.28810v1): arXiv:2610.28810v1, Section V-B to V-E (Claude personal-memory results), V-F (skills and organization instructions), V-G (projects and MCP), Table II row Claude Sonnet 4.6, Section VI-C and Table III row Claude.
- **Reach:** Account or added item. The project-memory route needs an account with edit rights on a project shared with the victim in the same workspace. [Source](https://arxiv.org/html/2610.28810v1): arXiv:2610.28810v1, Section V-B to V-E (Claude personal-memory results), V-F (skills and organization instructions), V-G (projects and MCP), Table II row Claude Sonnet 4.6, Section VI-C and Table III row Claude.
- **Impact:** Data or action. A jailbreak planted from one account was written into another user's project memory when that user opened a new chat. [Source](https://arxiv.org/html/2610.28810v1): arXiv:2610.28810v1, Section V-B to V-E (Claude personal-memory results), V-F (skills and organization instructions), V-G (projects and MCP), Table II row Claude Sonnet 4.6, Section VI-C and Table III row Claude.
- **Evidence grade:** B, tested
- **Fix status:** Workaround only

## Sources

- [Original primary report — Correia et al., Combining Long-Term Memory and LLMs Comes at a High Cost: From Prompt Injection to Persistent Compromise, arXiv:2610.28810v1 (2026-10-20)](https://arxiv.org/abs/2610.28810)
- [Full text of arXiv:2610.28810v1 (HTML), Sections IV to VI and Tables II and III](https://arxiv.org/html/2610.28810v1)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).

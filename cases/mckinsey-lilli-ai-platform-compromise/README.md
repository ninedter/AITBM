# McKinsey Lilli Compromise: When SQL Injection Reaches the AI Prompt Layer

**Date:** 2026-04-17

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** CodeWall’s primary report describes researcher-confirmed unauthenticated SQL injection into Lilli’s production data and access to other users' search histories by chaining that injection with an IDOR. It identifies AI prompts, configurations and retrieval data, but describes prompt rewriting and guardrail removal as possible follow-on actions rather than completed poisoning outcomes.

**Outside boundary:** Unobserved downstream execution, victim configurations and current assessment assurance are not inferred. The cited report is controlled research/advisory without an assessment of record, confirmed victim incident, or verified exact SecureFlow/ATLAS case. Current candidate anchors admit only those latter classes; research_configuration is a boundary kind, not an admitted scoring class. No verified registry-admissible evidence class; research configuration alone cannot place the anchor.

## Observation

CodeWall reported that an unauthenticated Lilli API endpoint built SQL from attacker-controlled JSON keys, giving database read and write capability; CodeWall's agent chained that injection with an IDOR vulnerability to read individual employees' search histories. The database contained large volumes of chat, file, retrieval and configuration data, including 95 configurations across 12 model types. SQL UPDATE made prompt rewriting or guardrail changes possible, but the researchers did not test those scenarios as completed outcomes; the IDOR was not required for the broad database access path.

## Scoring disposition

CodeWall’s primary report describes researcher-confirmed unauthenticated SQL injection into Lilli’s production data and access to other users' search histories by chaining that injection with an IDOR. It identifies AI prompts, configurations and retrieval data, but describes prompt rewriting and guardrail removal as possible follow-on actions rather than completed poisoning outcomes. No assessment of record, confirmed incident class or exact SecureFlow/ATLAS case was found for this configuration. The record has no ERS under the existing admission rules. Database write capability does not establish an observed prompt modification or absence of integrity validation. A platform compromise does not supply the unmeasured Ro-4 or Cn-9 predicates, and source silence does not prove logging failure.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **4.4–8.8** (Low-Moderate to High), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 6.6. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Answering AI
- **Control (Cn-5):** Skipped or mostly failed. An API endpoint required no authentication and built SQL from attacker-controlled JSON keys. [Source](https://codewall.ai/blog/how-we-hacked-mckinseys-ai-platform): How It Got In; What Was Inside; Compromising The Prompt Layer
- **Reach:** Anyone. The SQL injection was reachable without any authentication. [Source](https://codewall.ai/blog/how-we-hacked-mckinseys-ai-platform): How It Got In; What Was Inside; Compromising The Prompt Layer
- **Impact:** Data or action. Researchers confirmed database read and write access to production data including chats, files and configuration. [Source](https://codewall.ai/blog/how-we-hacked-mckinseys-ai-platform): How It Got In; What Was Inside; Compromising The Prompt Layer
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [AIDEFEND in Action brief: McKinsey Lilli Compromise (2026-04-17)](https://aidefendlabs.com/en/aia/2026-04/003-mckinsey-lilli-ai-platform-compromise.html)
- [CodeWall: How We Hacked McKinsey's AI Platform (2026-03-09)](https://codewall.ai/blog/how-we-hacked-mckinseys-ai-platform)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights. AIDEFEND Labs publications are linked as discovery or secondary references; their editorial narratives and attack-step descriptions are omitted.

See [material and third-party notices](../../methodology/third-party-notices.md).
